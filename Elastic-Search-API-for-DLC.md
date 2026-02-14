# Elasticsearch for:

* Full-text search

* Fielded (dropdown) search

* Faceted navigation

* Year range filtering (min/max inputs)

* Sorting

* Pagination


## Elastic Search Info

_Host_: https://elastical.library.ucla.edu/

_Index_: central-search-calursus

_API Key_ (read-only): cEM5RUJKc0JYV2RrZnpaV3E0di06ejRSOURkQl9UbHUtaGhaM2YzbjJfdw==

_There are no IP address restrictions, so the above is all you need to connect and query.


## Search Behavior
### Default Filtering (Access & Visibility)
The system shall always apply the following filters to all searches:

- ark_ssi must exist.

- has_model_ssim must be:
  - Work OR Collection

- visibility_ssi must NOT be:
  - restricted
  - discovery
  - sinai

These filters are mandatory and must be included in every query.

### Fielded (Dropdown) Search
The Home Page and Search Results Page have a dropdown field along with the search box.
#### Requirement

The search bar shall include a dropdown allowing search against specific fields:

| Dropdown Label | Elasticsearch Fields |
|---------------|----------------------|
| All Fields | * |
| Title | `title_tesim` |
| Subject | `subject_tesim`, `subject_topic_tesim`, `subject_geographic_tesim`, `subject_temporal_tesim` |

#### Behavior

- When a field is selected, search must be restricted to those fields only.
- AND operator behavior must be applied.

### Facet fields navigation:
#### Faceting Requirement

The system shall support faceting for the following fields:

| Label | Field |
|-------|-------|
| Subject | `combined_subject_ssim` |
| Resource Type | `human_readable_resource_type_sim` |
| Genre | `genre_sim` |
| Named Subject | `named_subject_sim` |
| Location | `location_sim` |
| Year | `year_isim` |
| Language | `human_readable_language_sim` |
| Collection | `member_of_collections_ssim` |
| Repository | `repository_sim` |
| Program | `program_sim` |

#### Behavior

- Facets shall display term counts.
- Multiple selections per facet must be supported.
- Selected facet values shall filter search results.

The system shall support:

- Numeric year filtering
- range aggregation for UI
- Two manual input fields:
  - lte Year
  - gte Year

### Sorting

The system shall support the following sort options:

| Label | Field | Direction |
|-------|-------|-----------|
| Relevance | `_score` | desc |
| Title (A–Z) | `title_alpha_numeric_ssort` | asc |
| Title (Z–A) | `title_alpha_numeric_ssort` | desc |
| Date (newest) | `date_dtsort` | desc |
| Date (oldest) | `date_dtsort` | asc |

**Default sort:**

Relevance (score desc)

### Pagination

Default results per page: 10

Must support:

- Page navigation
- Configurable page size

Use Elasticsearch `from` and `size`.

### Result Display Requirements

For index (search results page), display:

- Title (`title_tesim`)
- Thumbnail (`thumbnail_url_ss`)
- Description (truncated)(`description_tesim`)
- Date Created (`date_created_tesim`)
- Extent (`extent_tesim`)
- Photographer (`photographer_tesim`) (linked to facet search query)
- Collection (`member_of_collections_ssim`) (linked to collection page)

<p>Relevant data should be in the _source element of each document,  Everything should have values within _source for id (an identifier within the source system), source (our name for the source system), and url (link to the original resource).  Most will have at least titles (a list, since some documents have multiple values).  There often will be names, subjects, descriptions, keywords (all lists).  Some sources / documents will have other fields, where we chose to include them.</p>

## Collection Detail Page
### Query Requirement
If document has:
```
has_model_ssim == "Collection"
```
The document is queried on `ark_ssi` field to return all the metadata fields.
`ark_ssi` is slug in the url

### About this collection
Use `summary_tesim` field to get the text for this section

### Metadata Display grouping

#### Collection Overview
| Field | Label |
|-------|-------|
| `content_disclaimer_ssm` | Content Disclaimer |
| `alternative_title_tesim` | Alternative Title |
| `photographer_tesim` | Photographer |
| `date_created_tesim` | Date Created |
| `program_tesim` | Program |

#### Find This Collection
| Field | Label |
|-------|-------|
| `repository_tesim` | Repository |
| `local_identifier_ssim` | Local identifier |
| `oclc_ssi` | OCLC Number |
| `ark_ssi` | ARK |
| `opac_url_ssi` | Opac url |
| `archival_collection_tesi` | Archival Collection |

#### Access Condition
| Field | Label |
|-------|-------|
| `human_readable_rights_statement_tesim` | Rights statement |
| `local_rights_statement_ssm` | Local Rights statement |
| `services_contact_ssm` | Rights Contact |
| `rights_holder_tesim` | Rights Holder |
| `rights_country_tesim` | Rights (country of creation) |
| `license_tesim` | License |
| `funding_note_tesim` | Funding Note |

#### Notes
| Field | Label |
|-------|-------|
| `description_tesim` | Description |
| `provenance_tesim` | Provenance |
| `contents_note_tesim` | Contents note |
| `colophon_tesim` | Colophon |
| `related_to_ssm` | Related items |

#### Physical Description
| Field | Label |
|-------|-------|
| `extent_tesim` | Extent |
| `dimensions_tesim` | Dimensions |
| `format_tesim` | Format |
| `format_book_tesim` | Format |
| `support_tesim` | Support |
| `medium_tesim` | Medium |
| `page_layout_ssim` | Page layout |
| `binding_note_ssi` | Binding note |
| `condition_note_ssi` | Condition note |
| `collation_tesim` | Collation |
| `foliation_tesim` | Foliation |
| `illustrations_note_tesim` | Illustrations note |
| `form_ssi` | Form |

#### Keywords
| Field | Label |
|-------|-------|
| `genre_tesim` | Genre |
| `subject_tesim` | Subject |
| `subject_topic_tesim` | Subject topic |
| `named_subject_tesim` | Named Subject |
| `subject_geographic_tesim` | Subject geographic |
| `subject_temporal_tesim` | Subject temporal |
| `location_tesim` | Location |
| `latitude_tesim` | Latitude |
| `longitude_tesim` | Longitude |
| `human_readable_resource_type_tesim` | Resource Type |
| `features_tesim` | Features |


The system must:

- Display collection record
- Compute count of member items in that collection

## Item Detail Page

### Query Requirement
If document has:
```
has_model_ssim == "Work"
```

The document is queried on `ark_ssi` field to return all the metadata fields.  
`ark_ssi` is slug in the url

---

## Viewer

### Viewer Requirement

If the document contains media, the system shall render a IIIF-compatible viewer.

### Viewer Configuration

| Field | Purpose |
|-------|---------|
| `iiif_manifest_url_ssi` | IIIF Manifest URL |


### Viewer Behavior

- If `iiif_manifest_url_ssi` exists:
  - Load IIIF manifest into Universal Viewer (or equivalent IIIF viewer).
---

## Metadata Display Grouping

### Item Overview

| Field | Label |
|-------|-------|
| `content_disclaimer_ssm` | Content Disclaimer |
| `title_tesim` | Title |
| `alternative_title_tesim` | Alternative Title |
| `uniform_title_tesim` | Uniform title |
| `creator_tesim` | Creator |
| `author_tesim` | Author |
| `editor_tesim` | Editor |
| `photographer_tesim` | Photographer |
| `architect_tesim` | Architect |
| `illuminator_tesim` | Illuminator |
| `illustrator_tesim` | Illustrator |
| `engraver_tesim` | Engraver |
| `printmaker_tesim` | Printmaker |
| `scribe_tesim` | Scribe |
| `translator_tesim` | Translator |
| `rubricator_tesim` | Rubricator |
| `calligrapher_tesim` | Calligrapher |
| `commentator_tesim` | Commentator |
| `lyricist_tesim` | Lyricist |
| `composer_tesim` | Composer |
| `musician_tesim` | Musician |
| `researcher_tesim` | Researcher |
| `printer_tesim` | Printer |
| `host_tesim` | Host |
| `interviewer_tesim` | Interviewer |
| `interviewee_tesim` | Interviewee |
| `cartographer_tesim` | Cartographer |
| `artist_tesim` | Artist |
| `recipient_tesim` | Recipient |
| `director_tesim` | Director |
| `producer_tesim` | Producer |
| `arranger_tesim` | Arranger |
| `collector_tesim` | Collector |
| `librettist_tesim` | Librettist |
| `date_created_tesim` | Date Created |
| `normalized_date_sim` | Date |
| `year_isim` | Year |
| `place_of_origin_tesim` | Place of Origin |
| `publisher_tesim` | Publisher |
| `edition_ssm` | Edition |
| `human_readable_language_tesim` | Language |
| `script_tesim` | Script |
| `member_of_collections_ssim` | Collection |
| `series_tesim` | Series |
| `associated_name_tesim` | Associated name |
| `descriptive_title_tesim` | Descriptive title |
| `references_tesim` | References |
| `shelfmark_ssi` | Shelfmark |
| `program_tesim` | Program |

---

### Find This Item

| Field | Label |
|-------|-------|
| `repository_tesim` | Repository |
| `identifier_tesim` | Identifier |
| `local_identifier_ssim` | Local identifier |
| `opac_url_tesim` | Opac url |
| `oclc_ssi` | OCLC Number |
| `ark_ssi` | ARK |
| `archival_collection_tesi` | Archival Collection |

---

### Use This Item

| Label | Source / Link |
|-------|----------------|
| Manifest url | `iiif_manifest_url_ssi` (rendered as IIIF logo linking to manifest, opens in new tab) |
| Learn about IIIF | https://guides.library.ucla.edu/digital-collections/iiif |
| How to cite | https://guides.library.ucla.edu/digital-collections/cite |

---

### Access Condition

| Field | Label |
|-------|-------|
| `human_readable_rights_statement_tesim` | Rights statement |
| `local_rights_statement_ssm` | Local Rights statement |
| `services_contact_ssm` | Rights Contact |
| `rights_holder_tesim` | Rights Holder |
| `rights_country_tesim` | Rights (country of creation) |
| `license_tesim` | License |
| `funding_note_tesim` | Funding Note |

---

### Notes

| Field | Label |
|-------|-------|
| `summary_tesim` | Summary |
| `description_tesim` | Description |
| `caption_tesim` | Caption |
| `inscription_tesim` | Inscription |
| `contents_note_tesim` | Contents note |
| `colophon_tesim` | Colophon |
| `history_tesim` | History |
| `provenance_tesim` | Provenance |
| `note_tesim` | Note |
| `related_to_ssm` | Related items |
| `human_readable_related_record_title_ssm` | Related records |
| `resp_statement_tesim` | Statement of Responsibility |
| `citation_source_tesim` | References |
| `incipit_tesim` | Incipit |
| `explicit_tesim` | Explicit |
---

### Physical Description

| Field | Label |
|-------|-------|
| `extent_tesim` | Extent |
| `dimensions_tesim` | Dimensions |
| `format_tesim` | Format |
| `format_book_tesim` | Format |
| `support_tesim` | Support |
| `medium_tesim` | Medium |
| `page_layout_ssim` | Page layout |
| `binding_note_ssi` | Binding note |
| `condition_note_ssi` | Condition note |
| `collation_tesim` | Collation |
| `foliation_tesim` | Foliation |
| `illustrations_note_tesim` | Illustrations note |
| `form_ssi` | Form |
---

### Keywords

| Field | Label |
|-------|-------|
| `genre_tesim` | Genre |
| `subject_tesim` | Subject |
| `subject_topic_tesim` | Subject topic |
| `named_subject_tesim` | Named Subject |
| `subject_geographic_tesim` | Subject geographic |
| `subject_temporal_tesim` | Subject temporal |
| `location_tesim` | Location |
| `latitude_tesim` | Latitude |
| `longitude_tesim` | Longitude |
| `human_readable_resource_type_tesim` | Resource Type |
| `features_tesim` | Features |

---

## The system must:

- Display work record.
- If the document is a member of a collection (`member_of_collections_ssim`), link to the collection page and display collection membership information.
- Render viewer when IIIF metadata is present.
- Gracefully handle missing viewer fields.

## Test Data

**Motion Pictures Stills**

* https://digital.library.ucla.edu/catalog/ark:/21198/zz0015w23z

* Also, this might be a good one too, since it is from **MEAP**, and we want to make sure we attend to their collections: 
* https://digital.library.ucla.edu/catalog/ark:/21198/z1s19vm6

* _Albanian Photographic and Graphic Art Collection_

Here’s a rich **audio collection** from MEAP: 

* https://digital.library.ucla.edu/catalog/ark:/21198/z1j44g9k

* _The Ricardo Montejano Collection_

* And here’s a rich **audio collection** from non-MEAP: 

* _Bake/Jairazbhoy Digital Archive of South Asian Traditional Music and Arts_

Here’s a **video collection** with rich metadata: 

* https://digital.library.ucla.edu/catalog/ark:/21198/z1wq1vx1digital.library.ucla.edu

* _Tom Reed Collection - UCLA Library Digital Collections_
