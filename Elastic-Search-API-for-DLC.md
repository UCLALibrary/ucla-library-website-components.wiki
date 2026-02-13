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
