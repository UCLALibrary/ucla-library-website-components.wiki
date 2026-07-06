## Quick checklist for your library
* ✅ No fixed <h*> in reusable components
* ✅ Use as or level props
* ✅ Styling is independent of semantic tag
* ✅ Offer slot-based escape hatches
* ✅ Document accessibility responsibility

### “unstyled” or “headless” variants for maximum flexibility
```js
<template>
  <div class="card">
    <slot name="title" />
    <slot />
  </div>
</template>
```

### Usage
```js
<Card>
  <template #title>
    <h3>Accessible Title</h3>
  </template>
</Card>
```

---

### A semantic “as” prop
```vue
<script setup>
defineProps({
  title: String,
  as: {
    type: String,
    default: 'h2'
  }
})
</script>

<template>
  <component :is="as" class="card-title">
    {{ title }}
  </component>
</template>

### Usage
```vue
<Card title="Section" as="h3" />
```

---
---

## Rules for Links

## 🔗 Accessible Links — PR Review Checklist

### ✅ Semantics & Structure
- [ ] All links use proper `<a>` elements  
- [ ] Every link includes a valid `href` attribute  
- [ ] No “fake links” (e.g., `<span>`/`<div>` with click handlers)  

---

### ✅ Links vs Buttons
- [ ] Links are used **only for navigation**  
- [ ] Buttons are used **only for actions** (e.g., modals, toggles)  
- [ ] No links styled as buttons unless they navigate  

---

### ✅ Link Text Quality
- [ ] Link text is **descriptive and specific**  
- [ ] Link purpose is clear **out of context**  
- [ ] No vague text like “click here” or “learn more”  
- [ ] Link text does **not include the word “link”**  

---

### ✅ Accessible Naming
- [ ] Link has **programmatically determinable text** (inside `<a>`)  
- [ ] No raw URLs used as link text unless meaningful  
- [ ] Additional context provided via ARIA if visible text is unclear  

---

### ✅ Consistency
- [ ] Identical link text always goes to the **same destination**  
- [ ] Different destinations have **unique link text**  
- [ ] No duplicate labels pointing to different URLs  

---

### ✅ Behavior Disclosure
- [ ] Links opening new tabs/windows are clearly indicated  
- [ ] External links are identified (if applicable)  
- [ ] File downloads (PDF, Word, etc.) are labeled with file type  
- [ ] Icons (if used) include appropriate alt text or ARIA labels  

---

### ✅ Visual Design
- [ ] Links are visually distinguishable from surrounding text  
- [ ] Links are not identified by **color alone**  
- [ ] Contrast between link text and body text is ≥ 3:1 (if color-only distinction is used)  
- [ ] Underlines are present (or equivalent strong visual cue)  

---

### ✅ Focus & Interaction
- [ ] Links have a **visible focus indicator**  
- [ ] Focus state is clear and easy to see  
- [ ] Default focus is not removed without replacement  

---

### ✅ Keyboard Accessibility
- [ ] All links are reachable via keyboard (Tab key)  
- [ ] Links can be activated with keyboard (Enter key)  
- [ ] No keyboard traps or skipped elements  

---

### ✅ Screen Reader Experience
- [ ] Links make sense when read in a **list of links**  
- [ ] No ambiguity when navigating without surrounding content  

---

### 🚫 Common Anti-Patterns to Flag
- [ ] “Click here” / “Read more” without context  
- [ ] JavaScript-only links without `<a>`  
- [ ] Links that look like buttons but navigate (or vice versa)  
- [ ] Missing focus styles  
- [ ] Multiple identical links with different destinations  

---

**Reviewer Note:**  
If any item fails, request changes before approval—link accessibility directly impacts navigation, usability, and WCAG compliance.

---

## Focusable elements SHOULD have enhanced visual focus indicator styles.
https://dequeuniversity.com/class/semantic-structure-wcag-2.2/links/visual-focus-indicator

Although not typically required for minimum compliance with guidelines, users with low vision can benefit greatly from enhanced visual focus indicators on links, buttons, form elements, and other focusable items. Enhancements can include a different background color, different font color, outline, or border.

### When creating enhanced visual focus indicators, consider all of the following:

+ links — a:focus {...}
+ buttons — button:focus {...}
+ inputs — note that a single style may be sufficient for all inputs, depending on the design (e.g. input:focus {...}, but the styles can also be specified for individual inputs:
    + text inputs — input[type=text]:focus {...}
    + image inputs — input[type=image]:focus {...}
    + submit buttons — input[type=submit]:focus {...}
    + radio buttons — input[type=radio]:focus {...}
    + All other input types
+ checkboxes — input[type=checkbox]:focus {...}
+ drop-down selection inputs — select:focus {...}
+ textarea fields — textarea:focus {...}

#### ARIA controls:

+ ARIA links — [role=link]:focus {...}
+ ARIA buttons — [role=button]:focus {...}
+ ARIA inputs — [role=radio], [role=checkbox], etc.
+ ARIA tabs — [role=tab]:focus {...}
+ All other focusable custom ARIA controls
+ All other focusable items

---

## Summary and Checklist
https://dequeuniversity.com/class/semantic-structure-wcag-2.2/summary


# External Links

A link to an external site **may** indicate that it leads to an external site.

It can be helpful for users to know when a link will take them away from the current website to a different website. Including a text indication (e.g., **"link leads to an external site"**) or an icon with equivalent alt text are two of the most common ways to indicate this. Ensure the indication is available to both sighted users and blind screen reader users.

## Good Example: Text indication that the link goes to an external site

The link in this example includes a text note at the end of the link indicating that it leads to an external site.

```html
<p><a href="http://www.google.com/">Google (link leads to an external site)</a></p>
```

## Bad Example: No indication that the link goes to an external site

Although the link leads to an external site, there is no clear indication that it does.

```html
<p><a href="http://www.google.com/">Google</a></p>
```