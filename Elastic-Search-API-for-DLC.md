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


#### Facet fields used under Filters:
1. combined_subject_ssim -> `Subject`
2. human_readable_resource_type_sim -> `Resource Type`
3. genre_sim -> `Genre`
4. named_subject_sim -> `Names`
5. location_sim -> `Location`
6. human_readable_language_sim -> Language
7. member_of_collections_ssim -> Collection
8. repository_sim -> Repository
9. program_sim -> Program

Default Search requirement:
1. 


Relevant data should be in the _source element of each document,  Everything should have values within _source for id (an identifier within the source system), source (our name for the source system), and url (link to the original resource).  Most will have at least titles (a list, since some documents have multiple values).  There often will be names, subjects, descriptions, keywords (all lists).  Some sources / documents will have other fields, where we chose to include them.

Test Data

Motion Pictures Stills
https://digital.library.ucla.edu/catalog/ark:/21198/zz0015w23z

Also, this might be a good one too, since it is from MEAP, and we want to make sure we attend to their collections: https://digital.library.ucla.edu/catalog/ark:/21198/z1s19vm6
Albanian Photographic and Graphic Art Collection

Here’s a rich audio collection from MEAP: 
https://digital.library.ucla.edu/catalog/ark:/21198/z1j44g9k
The Ricardo Montejano Collection 

And here’s a rich audio collection from non-MEAP: 
Bake/Jairazbhoy Digital Archive of South Asian Traditional Music and Arts 

Here’s a video collection with rich metadata: 
https://digital.library.ucla.edu/catalog/ark:/21198/z1wq1vx1digital.library.ucla.edu
Tom Reed Collection - UCLA Library Digital Collections
