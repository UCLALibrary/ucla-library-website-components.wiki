# Release authentication incident — October 2026

**Repository:** [UCLALibrary/ucla-library-website-components](https://github.com/UCLALibrary/ucla-library-website-components)  
**Incident dates:** October 20–22, 2026  
**Status:** Git authentication resolved; Nuxt release orchestration is a separate follow-up  
**Confidence:** High that the Git/libcurl compatibility regression explains the timing; the original failed HTTP exchange was not captured in full.

## Summary

Releases of the Vue Component Library and Nuxt Module use GitHub Actions, `semantic-release`, and a classic GitHub Personal Access Token (PAT). The release on October 14 succeeded, but the next release on October 20 failed with HTTP 401 when `@semantic-release/git` attempted to push the release commit and tags to `main`.

The workflow, PAT, and Git version had not changed. The GitHub-hosted Ubuntu 24.04 runner image **had** changed: the newer image contained Ubuntu's October 14 libcurl security update. That update exposed a compatibility issue in Git's handling of credential-bearing HTTPS URLs. Our workflow used `GH_TOKEN`, which could produce a URL with the PAT as a username and an empty password. Diagnostic tests reproduced the token-only failure, whereas the `x-access-token:PAT` URL worked.

**Resolution:** Use `GITHUB_TOKEN` instead of `GH_TOKEN` in the two semantic-release steps, while retaining the same classic PAT. The subsequent Vue Component Library release succeeded and published version `1.93.0`.

## Impact

- The October 20 and 21 release attempts failed during Git authentication; pending Vue package changes were not released at that time.
- Once authentication was corrected on October 22, semantic-release processed the outstanding commits and released Vue Component Library **`1.93.0`**.
- The Nuxt Module did **not** receive a corresponding new version in that run. Its force-commit step was skipped because the workflow's `paths-filter` condition examined the latest triggering changes rather than whether Vue had actually published. The unconditional Nuxt publish then attempted to republish **`1.5.9`** and received an npm **403**. This is a **separate release-orchestration issue**, not a continuation of the Git authentication failure.

## Timeline and evidence

| Date (UTC) | Evidence / event | Result |
| --- | --- | --- |
| October 14, 2026 | [Successful Actions run `38609094433`](https://github.com/UCLALibrary/ucla-library-website-components/actions/runs/38609094433) on Ubuntu runner image `20261004.327.1`; Git `2.55.0` | `@semantic-release/git` prepared and pushed Vue `1.92.0` and Nuxt `1.5.9`. |
| October 14, 2026 | Ubuntu issued [USN-8932-1](https://ubuntu.com/security/notices/USN-8932-1), including the curl/libcurl fix related to [CVE-2026-94266](https://curl.se/docs/CVE-2026-94266.html). | Ubuntu 24.04 curl/libcurl package advanced from `8.5.0-2ubuntu10.15` to `8.5.0-2ubuntu10.16`. |
| October 18–19, 2026 | [GitHub Actions Ubuntu 24.04 runner image `20261018.339.1`](https://github.com/actions/runner-images/releases/tag/ubuntu24%2F20261018.339) incorporated the updated package. | Runner environment changed despite the workflow and Git version remaining unchanged. |
| October 20, 2026 | [Failed Actions run `39500841779`](https://github.com/UCLALibrary/ucla-library-website-components/actions/runs/39500841779) on image `20261018.339.1`; Git `2.55.0` | `@semantic-release/git` found two files to commit, then `git push --tags ... HEAD:main` failed with HTTP 401. |
| October 21–22, 2026 | Controlled diagnostic workflow tested GitHub API access, token-only HTTPS URLs, and `x-access-token:PAT` Git pushes. | The classic PAT and repository permissions were valid; token-only push failed; explicit Basic authentication and `x-access-token:PAT` pushes (including a tag) succeeded. |
| October 22, 2026 | The two semantic-release steps changed from `GH_TOKEN` to `GITHUB_TOKEN`, both referencing the **same** PAT secret. | Vue `1.93.0` was released and published; the Git HTTP 401 was resolved. |

### Relevant error

```text
@semantic-release/git: Found 2 file(s) to commit
Command failed with exit code 1:
git push --tags https://[secure]@github.com/UCLALibrary/ucla-library-website-components HEAD:main
error: RPC failed; HTTP 401 curl 22 The requested URL returned error: 401
```

`[secure]` is a log-redaction marker; it does not show the actual token or prove which credential format Git used.

## Technical root-cause analysis

### 1. The security update changed libcurl's reported URL

The curl fix for CVE-2026-94266 prevents credentials from appearing in the value returned by `CURLINFO_EFFECTIVE_URL`. This is an appropriate security fix. However, affected Git versions compared the original, credential-bearing URL directly with the value returned by libcurl to detect redirects.

If those URLs differed only because libcurl removed credentials, Git could **mistakenly infer a redirect**, discard stored HTTP authentication, and try a subsequent operation without the original credentials. Git's upstream fix, [`76524c2604` — `http: handle curl stripping creds from effective url`](https://github.com/git/git/commit/76524c2604), explicitly describes and addresses that regression. [Ubuntu bug #2171054](https://bugs.launchpad.net/ubuntu/+source/git/+bug/2171054) documents the failure after the curl security update, including misleading redirect warnings. The affected Git `2.55.0` environment in our runs had not incorporated the compatibility fix.

### 2. Our semantic-release token formatting exposed the regression

In the installed semantic-release implementation (`24.2.9`), the Git authentication fallback distinguishes `GH_TOKEN` from `GITHUB_TOKEN` when running inside GitHub Actions. With only the corresponding variable set, the effective URL credential could be:

| Variable | Illustrative Git HTTPS URL | Meaning |
| --- | --- | --- |
| `GH_TOKEN` | `https://TOKEN@github.com/ORG/REPO` | PAT as username; empty password |
| `GITHUB_TOKEN` | `https://x-access-token:TOKEN@github.com/ORG/REPO` | Username `x-access-token`; PAT as password |

**No PAT value is shown here.** Both configurations use the same classic PAT. The change is in the credential format, not token type, scope, owner, or expiration.

An independent [Renovate report from October 15](https://github.com/renovatebot/renovate/discussions/47071) reproduced this precise split after the same libcurl package upgrade: a token-only URL stopped working, while `x-access-token:TOKEN` continued working. A related [semantic-release issue from 2022](https://github.com/semantic-release/semantic-release/issues/2636) had previously documented different `GH_TOKEN` and `GITHUB_TOKEN` authentication behavior.

### 3. Why October 14 worked and October 20 failed

The successful October 14 release used runner image `20261004.327.1`, built before the curl security update. The failed October 20 release used image `20261018.339.1`, which included that update. Git remained `2.55.0` across both runs. Historical logs show that **both** runs entered `@semantic-release/git`'s `prepare` step; the October 14 run successfully prepared both package releases, while the October 20 run failed on the Vue Git push.

This matches the upstream Git/libcurl regression and our token-format experiments. **We did not capture an HTTP-header trace from the original failed October 20 push**, so the precise sequence of unauthenticated requests in that historical run is inferred from the independent reproductions. The Git/libcurl regression is therefore the **probable underlying root cause**, not a directly captured packet-level finding.

## Fix implemented

In [`.github/workflows/publish-to-npm.yml`](https://github.com/UCLALibrary/ucla-library-website-components/blob/main/.github/workflows/publish-to-npm.yml), both semantic-release invocations now use:

```yaml
- name: Release
  env:
    GITHUB_TOKEN: ${{ secrets.PAT_SEMENTIC_RELEASE_AND_ESLINT }}
  run: pnpm --filter @ucla-library-monorepo/ucla-library-website-components exec -- semantic-release -e semantic-release-monorepo

- name: Release Nuxt Module
  env:
    GITHUB_TOKEN: ${{ secrets.PAT_SEMENTIC_RELEASE_AND_ESLINT }}
  run: pnpm --filter @ucla-library/component-library-nuxt-module exec -- semantic-release -e semantic-release-monorepo
```

The secret name is preserved as it exists in the repository. **The underlying classic PAT was not replaced.** No branch protection or PAT scope change was required. The fix was validated by diagnostic pushes and by the subsequent successful production Vue release.

## Lessons learned and follow-up

- **Runner images are dependencies.** An unchanged workflow can break when system libraries change underneath it. Compare image build identifiers and installed package versions, not just Node and `git --version`.
- **Prefer explicit GitHub HTTPS credential formats.** Keep the working `GITHUB_TOKEN` configuration; do not roll back a security update merely to preserve token-only authentication.
- **Keep secrets out of diagnostics.** Use masked placeholders in logs, examples, and incident records. Do not paste actual PATs or enable verbose Git HTTP tracing with real credentials in shared logs.
- **Separate Nuxt release orchestration work.** Trigger the Nuxt force commit based on a successful new Vue publication, account for already-published Vue versions requiring recovery, and publish Nuxt only when semantic-release created a new version. The October 22 Nuxt npm 403 was unrelated to the Git 401.

## References

1. [Ubuntu security notice USN-8932-1 (October 14, 2026)](https://ubuntu.com/security/notices/USN-8932-1)
2. [curl advisory — CVE-2026-94266](https://curl.se/docs/CVE-2026-94266.html)
3. [GitHub Actions runner-image release — Ubuntu 24.04, October 18 build](https://github.com/actions/runner-images/releases/tag/ubuntu24%2F20261018.339)
4. [Git upstream compatibility fix `76524c2604`](https://github.com/git/git/commit/76524c2604)
5. [Ubuntu bug #2171054 — Git credential/redirect regression](https://bugs.launchpad.net/ubuntu/+source/git/+bug/2171054)
6. [Renovate discussion #47071 — Reproduction on libcurl `8.5.0-2ubuntu10.16`](https://github.com/renovatebot/renovate/discussions/47071)
7. [semantic-release issue #2636 — GitHub Actions token authentication](https://github.com/semantic-release/semantic-release/issues/2636)
8. [Successful workflow run, October 14](https://github.com/UCLALibrary/ucla-library-website-components/actions/runs/38609094433) and [failed workflow run, October 20](https://github.com/UCLALibrary/ucla-library-website-components/actions/runs/39500841779)

## Acknowledgments and AI-assisted research disclosure

This incident was investigated using repository GitHub Actions logs, source-code inspection, controlled Git authentication tests, and the primary technical sources linked above.

- **Grok (xAI):** Contributed independent research connecting the October 2026 Ubuntu libcurl security update, Git compatibility regression, runner-image changes, and the different token URL formats; provided a detailed causal timeline.
- **ChatGPT (OpenAI):** Assisted with semantic-release source-code analysis, interpretation of workflow logs and authentication tests, cross-checking upstream documentation, and drafting this incident record.
- **Upstream investigators and maintainers:** Credit belongs to the curl, Git, Ubuntu, GitHub Actions, Renovate, and semantic-release communities for identifying, reproducing, documenting, and addressing the underlying software behavior.

AI-generated explanations were treated as research assistance, not as primary evidence. Technical conclusions are based on the linked project documentation, upstream fixes and bug reports, and the repository's observed behavior. The repository maintainers are responsible for review and publication of this wiki entry.


Most of the releases in the past have failed mostly due to PAT expiration. This personal token is a classic GitHub token created by @pghorpade

