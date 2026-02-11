# Craft CMS API Info:

_EndPoint_: https://test-craft.library.ucla.edu/api

_No Key needed as the API is public_

## Homepage:

### Query
```
query MyQuery {
  entry(section: "dcpHomepage") {
    titleGeneral
    featuredDigitalCollections {
      title
      summary
      image {
        ...Image
      }
      to: externalResourceUrl
    }
  }
}
fragment Image on AssetInterface {
    id
    src: url(transform: "fullscreen")
    height(transform: "fullscreen")
    width(transform: "fullscreen")
    srcset(sizes: ["375", "960", "1280", "1920", "2560"])
    alt: altText
    focalPoint
}
```
### Sample data
```
{
  "data": {
    "entry": {
      "titleGeneral": "UCLA Library Digital Collections",
      "featuredDigitalCollections": [
        {
          "title": "Los Angeles Times Photographic Collection",
          "summary": "<p>Collection consists of photonegatives documenting events and people in So. CA and photographic prints documenting events and people in So. CA, the US, and the world. The material originates from the Los Angeles Times newspaper and includes glass negatives (ca. 1918-1932), nitrate negatives (ca. 1925-45), and safety negatives (ca. 1935-1990). Also includes prints and negatives from the Los Angeles Times Orange County and San Diego bureaus.</p>",
          "image": [
            {
              "id": "4697773",
              "src": "https://static.library.ucla.edu/craftassetstest/images/_fullscreen/la-times-c0e4e5c6c38798ce8c7cd730fd56f519baa8da1c926c265a8fed3fcf1c7e4269.jpg",
              "height": 2286,
              "width": 2560,
              "srcset": "https://static.library.ucla.edu/craftassetstest/images/_375xAUTO_crop_center-center_none/la-times-c0e4e5c6c38798ce8c7cd730fd56f519baa8da1c926c265a8fed3fcf1c7e4269.jpg 375w, https://static.library.ucla.edu/craftassetstest/images/_960xAUTO_crop_center-center_none/la-times-c0e4e5c6c38798ce8c7cd730fd56f519baa8da1c926c265a8fed3fcf1c7e4269.jpg 960w, https://static.library.ucla.edu/craftassetstest/images/_1280xAUTO_crop_center-center_none/la-times-c0e4e5c6c38798ce8c7cd730fd56f519baa8da1c926c265a8fed3fcf1c7e4269.jpg 1280w, https://static.library.ucla.edu/craftassetstest/images/_1920xAUTO_crop_center-center_none/la-times-c0e4e5c6c38798ce8c7cd730fd56f519baa8da1c926c265a8fed3fcf1c7e4269.jpg 1920w, https://static.library.ucla.edu/craftassetstest/images/_2560xAUTO_crop_center-center_none/la-times-c0e4e5c6c38798ce8c7cd730fd56f519baa8da1c926c265a8fed3fcf1c7e4269.jpg 2560w",
              "alt": "la times",
              "focalPoint": [
                0.5,
                0.5
              ]
            }
          ],
          "to": "https://digital.library.ucla.edu/catalog/ark:/21198/zz0002np7z"
        },
        {
          "title": "Carteles de Cine",
          "summary": "<p>Over 1300 posters from 1960s-2016 designed by Cuban artists for both Cuban and foreign films, film festivals, and film related special events. Posters were commissioned by Cinemateca de Cuba, part of Instituto Cubano del Arte e Industria Cinematográficos.</p>",
          "image": [
            {
              "id": "4699662",
              "src": "https://static.library.ucla.edu/craftassetstest/images/_fullscreen/fcaed1722583ab9cc1eea13de0c2de4dc817285f.png",
              "height": 3012,
              "width": 2560,
              "srcset": "https://static.library.ucla.edu/craftassetstest/images/_375xAUTO_crop_center-center_none/fcaed1722583ab9cc1eea13de0c2de4dc817285f.png 375w, https://static.library.ucla.edu/craftassetstest/images/_960xAUTO_crop_center-center_none/fcaed1722583ab9cc1eea13de0c2de4dc817285f.png 960w, https://static.library.ucla.edu/craftassetstest/images/_1280xAUTO_crop_center-center_none/fcaed1722583ab9cc1eea13de0c2de4dc817285f.png 1280w, https://static.library.ucla.edu/craftassetstest/images/_1920xAUTO_crop_center-center_none/fcaed1722583ab9cc1eea13de0c2de4dc817285f.png 1920w, https://static.library.ucla.edu/craftassetstest/images/_2560xAUTO_crop_center-center_none/fcaed1722583ab9cc1eea13de0c2de4dc817285f.png 2560w",
              "alt": "carteles de cine",
              "focalPoint": [
                0.5,
                0.5
              ]
            }
          ],
          "to": "https://digital.library.ucla.edu/catalog/ark:/21198/z1db9vb9"
        },
        {
          "title": "Modern Endangered Archives Program",
          "summary": "<p>The Modern Endangered Archive Program (MEAP) funds documentation and digitization to preserve global cultural heritage.</p>",
          "image": [
            {
              "id": "4699665",
              "src": "https://static.library.ucla.edu/craftassetstest/images/_fullscreen/b4b2e59e0317f412d6c6ba35c5f1a4de322800ea.png",
              "height": 3014,
              "width": 2560,
              "srcset": "https://static.library.ucla.edu/craftassetstest/images/_375xAUTO_crop_center-center_none/b4b2e59e0317f412d6c6ba35c5f1a4de322800ea.png 375w, https://static.library.ucla.edu/craftassetstest/images/_960xAUTO_crop_center-center_none/b4b2e59e0317f412d6c6ba35c5f1a4de322800ea.png 960w, https://static.library.ucla.edu/craftassetstest/images/_1280xAUTO_crop_center-center_none/b4b2e59e0317f412d6c6ba35c5f1a4de322800ea.png 1280w, https://static.library.ucla.edu/craftassetstest/images/_1920xAUTO_crop_center-center_none/b4b2e59e0317f412d6c6ba35c5f1a4de322800ea.png 1920w, https://static.library.ucla.edu/craftassetstest/images/_2560xAUTO_crop_center-center_none/b4b2e59e0317f412d6c6ba35c5f1a4de322800ea.png 2560w",
              "alt": "meap",
              "focalPoint": [
                0.5,
                0.5
              ]
            }
          ],
          "to": "https://digital.library.ucla.edu/catalog?f%5Bhas_model_ssim%5D%5B%5D=Collection&f%5Bprogram_sim%5D%5B%5D=Modern+Endangered+Archives+Program"
        },
        {
          "title": "Material Culture of the Tule Lake Japanese Language Library",
          "summary": "<p>The Tule Lake Japanese Language Library (Tsūri Rēki Nihongo Toshokan was conceptualized, created, and administered by incarcerated Japanese Americans and Japanese immigrants at the Tule Lake Internment Camp in Newell, California</p>",
          "image": [
            {
              "id": "4699668",
              "src": "https://static.library.ucla.edu/craftassetstest/images/_fullscreen/9b4feff8c6c42b2520b3b392df4e80ba966bfcf0.png",
              "height": 3021,
              "width": 2560,
              "srcset": "https://static.library.ucla.edu/craftassetstest/images/_375xAUTO_crop_center-center_none/9b4feff8c6c42b2520b3b392df4e80ba966bfcf0.png 375w, https://static.library.ucla.edu/craftassetstest/images/_960xAUTO_crop_center-center_none/9b4feff8c6c42b2520b3b392df4e80ba966bfcf0.png 960w, https://static.library.ucla.edu/craftassetstest/images/_1280xAUTO_crop_center-center_none/9b4feff8c6c42b2520b3b392df4e80ba966bfcf0.png 1280w, https://static.library.ucla.edu/craftassetstest/images/_1920xAUTO_crop_center-center_none/9b4feff8c6c42b2520b3b392df4e80ba966bfcf0.png 1920w, https://static.library.ucla.edu/craftassetstest/images/_2560xAUTO_crop_center-center_none/9b4feff8c6c42b2520b3b392df4e80ba966bfcf0.png 2560w",
              "alt": "tule",
              "focalPoint": [
                0.5,
                0.5
              ]
            }
          ],
          "to": "https://digital.library.ucla.edu/catalog/ark:/21198/z1qv83mc"
        },
        {
          "title": "Cashin (Bonnie) Collection of Fashion, Theater and Film Costume Design, 1913-2000",
          "summary": "<p>The collection contains Bonnie Cashin's personal archive documenting her design career. The collection includes Cashin's design illustrations, writings on design, contractual paperwork, photographs of her clothing designs, and press materials including press releases and editorial coverage of her work.</p>",
          "image": [
            {
              "id": "4699671",
              "src": "https://static.library.ucla.edu/craftassetstest/images/_fullscreen/75d68811f0934410c0d77c12384f396e255bf95a.png",
              "height": 3005,
              "width": 2560,
              "srcset": "https://static.library.ucla.edu/craftassetstest/images/_375xAUTO_crop_center-center_none/75d68811f0934410c0d77c12384f396e255bf95a.png 375w, https://static.library.ucla.edu/craftassetstest/images/_960xAUTO_crop_center-center_none/75d68811f0934410c0d77c12384f396e255bf95a.png 960w, https://static.library.ucla.edu/craftassetstest/images/_1280xAUTO_crop_center-center_none/75d68811f0934410c0d77c12384f396e255bf95a.png 1280w, https://static.library.ucla.edu/craftassetstest/images/_1920xAUTO_crop_center-center_none/75d68811f0934410c0d77c12384f396e255bf95a.png 1920w, https://static.library.ucla.edu/craftassetstest/images/_2560xAUTO_crop_center-center_none/75d68811f0934410c0d77c12384f396e255bf95a.png 2560w",
              "alt": "asdf",
              "focalPoint": [
                0.5,
                0.5
              ]
            }
          ],
          "to": "https://digital.library.ucla.edu/catalog/ark:/21198/zz0002bk1c"
        },
        {
          "title": "Patent Medicine Trade Cards",
          "summary": "<p>A collection of 247 patent medicine trade cards. Patent medicines were medical compounds sold under a variety of names and labels, though they were for the most part actually trademarked medicines, not patented. The trade cards are small, colorfully illustrated advertising cards touting a particular medicine and its many cures.</p>",
          "image": [
            {
              "id": "4699674",
              "src": "https://static.library.ucla.edu/craftassetstest/images/_fullscreen/4470ec786fb4f0a2d3781301f3e3ac2504e82837.png",
              "height": 3008,
              "width": 2560,
              "srcset": "https://static.library.ucla.edu/craftassetstest/images/_375xAUTO_crop_center-center_none/4470ec786fb4f0a2d3781301f3e3ac2504e82837.png 375w, https://static.library.ucla.edu/craftassetstest/images/_960xAUTO_crop_center-center_none/4470ec786fb4f0a2d3781301f3e3ac2504e82837.png 960w, https://static.library.ucla.edu/craftassetstest/images/_1280xAUTO_crop_center-center_none/4470ec786fb4f0a2d3781301f3e3ac2504e82837.png 1280w, https://static.library.ucla.edu/craftassetstest/images/_1920xAUTO_crop_center-center_none/4470ec786fb4f0a2d3781301f3e3ac2504e82837.png 1920w, https://static.library.ucla.edu/craftassetstest/images/_2560xAUTO_crop_center-center_none/4470ec786fb4f0a2d3781301f3e3ac2504e82837.png 2560w",
              "alt": "cherubs",
              "focalPoint": [
                0.5,
                0.5
              ]
            }
          ],
          "to": "https://digital.library.ucla.edu/catalog/ark:/21198/zz0002gwzg"
        },
        {
          "title": "Afri-Comics Collection",
          "summary": "<p>Afri-Comics were published in the mid-1970s as part of an initiative led by Eschel Rhoodie, Secretary of the Department of Information in the South African government from 1972 until 1977. With the approval of the Prime Minister of South Africa, John Vorster, and in collaboration with General H.</p>",
          "image": [
            {
              "id": "4699677",
              "src": "https://static.library.ucla.edu/craftassetstest/images/_fullscreen/6e339192703086f6b74243e3ca527767c72097e5.png",
              "height": 3384,
              "width": 2560,
              "srcset": "https://static.library.ucla.edu/craftassetstest/images/_375xAUTO_crop_center-center_none/6e339192703086f6b74243e3ca527767c72097e5.png 375w, https://static.library.ucla.edu/craftassetstest/images/_960xAUTO_crop_center-center_none/6e339192703086f6b74243e3ca527767c72097e5.png 960w, https://static.library.ucla.edu/craftassetstest/images/_1280xAUTO_crop_center-center_none/6e339192703086f6b74243e3ca527767c72097e5.png 1280w, https://static.library.ucla.edu/craftassetstest/images/_1920xAUTO_crop_center-center_none/6e339192703086f6b74243e3ca527767c72097e5.png 1920w, https://static.library.ucla.edu/craftassetstest/images/_2560xAUTO_crop_center-center_none/6e339192703086f6b74243e3ca527767c72097e5.png 2560w",
              "alt": "comic cover",
              "focalPoint": [
                0.5,
                0.5
              ]
            }
          ],
          "to": "https://digital.library.ucla.edu/catalog/ark:/21198/z13c38m4"
        },
        {
          "title": "Adams (Peggy Hamilton) Papers",
          "summary": "<p>Peggy Hamilton Adams was a costume and fashion designer, editor of the Los Angeles Times fotogravure fashion page (1921-34) and a host for local radio programs (1929-33) that dealt with fashion concerns of the modern woman.</p>",
          "image": [
            {
              "id": "4699680",
              "src": "https://static.library.ucla.edu/craftassetstest/images/_fullscreen/8e046a1fe4017bed0792f7f0fb6125dd394fa945.png",
              "height": 3245,
              "width": 2560,
              "srcset": "https://static.library.ucla.edu/craftassetstest/images/_375xAUTO_crop_center-center_none/8e046a1fe4017bed0792f7f0fb6125dd394fa945.png 375w, https://static.library.ucla.edu/craftassetstest/images/_960xAUTO_crop_center-center_none/8e046a1fe4017bed0792f7f0fb6125dd394fa945.png 960w, https://static.library.ucla.edu/craftassetstest/images/_1280xAUTO_crop_center-center_none/8e046a1fe4017bed0792f7f0fb6125dd394fa945.png 1280w, https://static.library.ucla.edu/craftassetstest/images/_1920xAUTO_crop_center-center_none/8e046a1fe4017bed0792f7f0fb6125dd394fa945.png 1920w, https://static.library.ucla.edu/craftassetstest/images/_2560xAUTO_crop_center-center_none/8e046a1fe4017bed0792f7f0fb6125dd394fa945.png 2560w",
              "alt": "portrait",
              "focalPoint": [
                0.5,
                0.5
              ]
            }
          ],
          "to": "https://digital.library.ucla.edu/catalog/ark:/21198/zz0008hs10"
        },
        {
          "title": "Adelbert Bartlett Papers, 1922-1950",
          "summary": "<p>elbert Bartlett was a commercial photographer based in Santa Monica, California, and the director of the Near East Relief Fund in Los Angeles. The collection contains photographs, clippings, correspondence, and stories relating to Bartlett's life as a commercial photographer.</p>",
          "image": [
            {
              "id": "4699683",
              "src": "https://static.library.ucla.edu/craftassetstest/images/_fullscreen/c39ef309a4bc4e5bf46f53c8e17d09b763b1d8a6.png",
              "height": 2023,
              "width": 2560,
              "srcset": "https://static.library.ucla.edu/craftassetstest/images/_375xAUTO_crop_center-center_none/c39ef309a4bc4e5bf46f53c8e17d09b763b1d8a6.png 375w, https://static.library.ucla.edu/craftassetstest/images/_960xAUTO_crop_center-center_none/c39ef309a4bc4e5bf46f53c8e17d09b763b1d8a6.png 960w, https://static.library.ucla.edu/craftassetstest/images/_1280xAUTO_crop_center-center_none/c39ef309a4bc4e5bf46f53c8e17d09b763b1d8a6.png 1280w, https://static.library.ucla.edu/craftassetstest/images/_1920xAUTO_crop_center-center_none/c39ef309a4bc4e5bf46f53c8e17d09b763b1d8a6.png 1920w, https://static.library.ucla.edu/craftassetstest/images/_2560xAUTO_crop_center-center_none/c39ef309a4bc4e5bf46f53c8e17d09b763b1d8a6.png 2560w",
              "alt": "home",
              "focalPoint": [
                0.5,
                0.5
              ]
            }
          ],
          "to": "https://digital.library.ucla.edu/catalog/ark:/21198/zz000s9bm1"
        }
      ]
    }
  }
}
```
## Header:

### Query
```
query HeaderMenuItems {
    primary: nodes(navHandle: "dcpPrimaryMenu", level: 1) {
        ...MenuItem
        children {
            ...MenuItem
        }
    }
}
fragment MenuItem on NodeInterface {
    id
    name: title
    to: url
    classes
    target: newWindow
}
```
### Sample Data
```
{
  "data": {
    "primary": [
      {
        "id": "4699625",
        "name": "Using Digital Collections Content",
        "to": "https://digital.library.ucla.edu/iiif_guide",
        "classes": null,
        "target": "",
        "children": []
      },
      {
        "id": "4699626",
        "name": "About",
        "to": "https://digital.library.ucla.edu/ursus_about",
        "classes": null,
        "target": "",
        "children": []
      },
      {
        "id": "4699627",
        "name": "Give Us Feedback",
        "to": "https://forms.gle/x2BV9dJMK241VsAJA",
        "classes": null,
        "target": "",
        "children": []
      }
    ]
  }
}
```
## Footer:
### Query
```
query FooterMenuItems {
    primary: nodes(navHandle: "dcpFooterNav", level: 1) {
        ...MenuItem
        children {
            ...MenuItem
        }
    }
}
fragment MenuItem on NodeInterface {
    id
    name: title
    to: url
    classes
    target: newWindow
}
```
### Sample Data
```
{
  "data": {
    "primary": [
      {
        "id": "4699628",
        "name": "Copyright and Collections",
        "to": "https://digital.library.ucla.edu/copyright_and_collections",
        "classes": null,
        "target": "",
        "children": []
      },
      {
        "id": "4699629",
        "name": "Privacy Policy",
        "to": "https://digital.library.ucla.edu/privacy_policy",
        "classes": null,
        "target": "",
        "children": []
      },
      {
        "id": "4699630",
        "name": "Contact Us",
        "to": "https://digital.library.ucla.edu/ursus_contact",
        "classes": null,
        "target": "",
        "children": []
      },
      {
        "id": "4699631",
        "name": "Give Us Feedback",
        "to": "https://forms.gle/x2BV9dJMK241VsAJA",
        "classes": null,
        "target": "",
        "children": []
      }
    ]
  }
}
```

## Static Pages:
### Query
```
query MyQuery($path: [String!]) {
  entry(section: "dcpGeneralContentPage", uri: $path) {
    title
    summary
    blocks: allFpb {
        id
        typeHandle
        ... on allFpb_associatedTopicCards_BlockType {
            ...BlockAssociatedTopicCardsFragment
        }
        ... on allFpb_bannerFeatured_BlockType {
            ...BlockBannerFeaturedFragment
        }
        ... on allFpb_cardWithImage_BlockType {
            ...BlockCardWithImageFragment
        }
        ... on allFpb_highlight_BlockType {
            ...BlockHighlightFragment
        }
        ... on allFpb_impactNumbersCarousel_BlockType {
            ...BlockImpactNumbersCarouselFragment
        }
        ... on allFpb_mediaGallery_BlockType {
            ...BlockMediaGalleryFragment
        }
        ... on allFpb_mediaWithText_BlockType {
            ...BlockMediaWithTextFragment
        }
        ... on allFpb_pullQuote_BlockType {
            ...BlockPullQuoteFragment
        }
        ... on allFpb_richText_BlockType {
            ...BlockRichTextFragment
        }
        ...on allFpb_simpleCards_BlockType {
            ...BlockSimpleCardsFragment
        }
        ... on allFpb_callToAction_BlockType {
            ...BlockCallToActionFragment
        }
        ... on allFpb_form_BlockType {
            ...BlockFormFragment
        }
        ... on allFpb_impactNumberCards_BlockType {
            ...BlockImpactNumberCardsFragment
        }
    }
    image {
      ...Image
    }
  }
}
fragment Image on AssetInterface {
  id
  src: url(transform: "fullscreen")
  height(transform: "fullscreen")
  width(transform: "fullscreen")
  srcset(sizes: ["375", "960", "1280", "1920", "2560"])
  alt: altText
  focalPoint
}
fragment BlockAssociatedTopicCardsFragment on ElementInterface {
    id
    typeHandle
    sectionTitle: titleGeneral
    sectionSummary: summary
    associatedTopicsFlexiblePageBlock {
        ... on associatedTopicsFlexiblePageBlock_associatedTopics_BlockType {
            id
            topics {
                title
                typeHandle
                externalResourceUrl
                uri
                text: summary
                uri
                iconName: illustrationsResourcesAndServices
            }
        }
    }
}
fragment BlockBannerFeaturedFragment on ElementInterface {
    id
    typeHandle
    sectionTitle: titleGeneral
    content: bannerFeatured {
        ... on bannerFeatured_internalContent_BlockType {
            id
            contentLink {
                contentType: sectionHandle
                title
                to: uri
                summary
                physicalDigital
                workshopOrEventSeriesType
                eventType {
                    title
                }
                eventDescription
                projectCategory: format
                articleCategory: articleCategories {
                    title
                }
                projectByline1: meapProjectTopic {
                    ... on meapProjectTopics_Category {
                        id
                        title
                    }
                }
                startDateWithTime
                    @formatDateTime(
                        format: "Y-m-d\\TH:i"
                        timezone: "America/Los_Angeles"
                    )
                endDateWithTime
                    @formatDateTime(
                        format: "Y-m-d\\TH:i"
                        timezone: "America/Los_Angeles"
                    )
                startDate
                    @formatDateTime(
                        format: "Y-m-d\\TH:i"
                        timezone: "America/Los_Angeles"
                    )
                endDate
                    @formatDateTime(
                        format: "Y-m-d\\TH:i"
                        timezone: "America/Los_Angeles"
                    )
                articleByline1: staffMember {
                    id
                    slug
                    uri
                    url
                    title
                }
                articleByline2: postDate
                articleLocations: associatedLocations {
                    id
                    title
                    to: uri
                    uri
                }
                projectLocations: region {
                    ... on meapProjectRegion_Category {
                        id
                        title
                    }
                }
                heroImage {
                    ... on heroImage_heroImage_BlockType {
                        image {
                            ...Image
                        }
                    }
                }
            }
        }
        ... on bannerFeatured_externalContent_BlockType {
            id
            image {
                ...Image
            }
            title: titleGeneral
            summary
            alignment
            # TODO using internal locations for external content will need component update
            # locations: associatedLocations {
            #       id
            #       title
            #       to: uri
            # }
            byline1
            byline2
            to: buttonUrl
            category
            contentType
        }
    }
}
fragment BlockCardWithImageFragment on ElementInterface {
    id
    typeHandle
    sectionTitle: titleGeneral
    sectionSummary: summary
    cardWithImage {
        id
        ... on cardWithImage_internalContent_BlockType {
            id
            typeHandle
            contentLink {
                id
                # category: typeHandle
                contentType: sectionHandle
                to: uri
                title
                text: summary
                eventDescription
                # prompt: buttonText
                projectCategory: format
                # eventCategory: eventType
                articleCategory: articleCategories {
                    title
                }
                projectByline1: meapProjectTopic {
                    ... on meapProjectTopics_Category {
                        id
                        title
                    }
                }
                articleByline1: staffMember {
                    id
                    to: uri
                    title
                }
                articleByline2: postDate
                ongoing
                startDateWithTime
                    @formatDateTime(
                        format: "Y-m-d\\TH:i"
                        timezone: "America/Los_Angeles"
                    )
                endDateWithTime
                    @formatDateTime(
                        format: "Y-m-d\\TH:i"
                        timezone: "America/Los_Angeles"
                    )
                startDate
                    @formatDateTime(
                        format: "Y-m-d\\TH:i"
                        timezone: "America/Los_Angeles"
                    )
                endDate
                    @formatDateTime(
                        format: "Y-m-d\\TH:i"
                        timezone: "America/Los_Angeles"
                    )
                eventType {
                    ... on eventType_Category {
                        id
                        title
                    }
                }
                associatedLocations {
                    id
                    title
                    to: uri
                    uri
                }
                projectLocations: region {
                    ... on meapProjectRegion_Category {
                        id
                        title
                    }
                }
                heroImage {
                    ... on heroImage_heroImage_BlockType {
                        id
                        image {
                            ...Image
                        }
                        altText
                    }
                }
            }
        }
        ... on cardWithImage_externalContent_BlockType {
            id
            typeHandle
            title: titleGeneral
            image {
                ...Image
            }
            byline1
            byline2
            category
            # location {
            #     id
            #     title
            # }
            text: summary
            to: externalLink
        }
    }
}
fragment BlockHighlightFragment on ElementInterface {
    id
    typeHandle
    sectionTitle: titleGeneral
    sectionSummary: summary
    highlight {
        ... on highlight_internalContent_BlockType {
            id
            typeHandle
            contentLink {
                id
                # category: typeHandle
                contentType: sectionHandle
                to: uri
                title
                text: summary
                eventDescription
                # prompt: buttonText
                projectCategory: format
                # eventCategory: eventType
                articleCategory: articleCategories {
                    title
                }
                projectByline1: meapProjectTopic {
                    ... on meapProjectTopics_Category {
                        id
                        title
                    }
                }
                articleByline1: staffMember {
                    id
                    to: uri
                    title
                }
                articleByline2: postDate
                ongoing
                startDateWithTime
                    @formatDateTime(
                        format: "Y-m-d\\TH:i"
                        timezone: "America/Los_Angeles"
                    )
                endDateWithTime
                    @formatDateTime(
                        format: "Y-m-d\\TH:i"
                        timezone: "America/Los_Angeles"
                    )
                startDate
                    @formatDateTime(
                        format: "Y-m-d\\TH:i"
                        timezone: "America/Los_Angeles"
                    )
                endDate
                    @formatDateTime(
                        format: "Y-m-d\\TH:i"
                        timezone: "America/Los_Angeles"
                    )
                eventType {
                    ... on eventType_Category {
                        id
                        title
                    }
                }
                associatedLocations {
                    id
                    title
                    to: uri
                    uri
                }
                projectLocations: region {
                    ... on meapProjectRegion_Category {
                        id
                        title
                    }
                }
                heroImage {
                    ... on heroImage_heroImage_BlockType {
                        id
                        image {
                            ...Image
                        }
                        altText
                    }
                }
            }
        }
        ... on highlight_externalContent_BlockType {
            id
            typeHandle
            title: titleGeneral
            image {
                ...Image
            }
            byline1
            byline2
            category
            # location {
            #     id
            #     title
            #     to: uri
            # }
            text: summary
            to: externalLink
        }
    }
}
fragment BlockImpactNumbersCarouselFragment on ElementInterface {
    id
    typeHandle
    sectionTitle: titleGeneral
    blocks: impactNumbersCarousel {
        ... on impactNumbersCarousel_impactNumbersCarousel_BlockType {
            id
            largeText: impactNumber
            mediumText: impactText
            smallDescriptor: summary
            image {
                ...Image
            }
        }
    }
}
fragment BlockMediaGalleryFragment on ElementInterface {
    dataId: id
    sectionTitle: titleGeneral
    sectionSummary: summary
    mediaGallery {
        dataId: id
        captionTitle: captionHeading
        captionText: caption
        altText
        sortOrder
        ... on mediaGallery_image_BlockType {
            item: imageFile {
                ...MediaAsset
            }
        }
        ... on mediaGallery_audio_BlockType {
            item: audioFile {
                ...MediaAsset
            }
            embedCode: audioEmbedCode
            coverImage {
              ...MediaAsset
            }
        }
        ... on mediaGallery_video_BlockType {
            item: videoFile {
                ...MediaAsset
            }
            embedCode: embedCode
            coverImage {
              ...MediaAsset
            }
        }
    }
}
fragment BlockMediaWithTextFragment on ElementInterface {
    dataId : id
    typeHandle
    sectionTitle: titleGeneral
    sectionSummary: summary
    mediaWithText {
        ... on mediaWithText_mediaEmbed_BlockType {
            titleLink: titleEmbed
            description
            coverImage {
                ...MediaAsset
            }
            buttonText
            buttonUrl
            embedCode
            typeMedia
        }
        ... on mediaWithText_mediaUpload_BlockType {
            titleUpload
            description
            buttonText
            buttonUrl
            coverImage {
                ...MediaAsset
            }
            item: upload {
                ...MediaAsset
            }
            typeMedia
        }
    }
}
fragment BlockPullQuoteFragment on ElementInterface {
    id
    typeHandle
    pullQuote {
        ... on pullQuote_pullQuote_BlockType {
            text
            attribution
        }
    }
}
fragment BlockRichTextFragment on ElementInterface {
    richText
    typeHandle
    sectionTitle: titleGeneral
}
fragment BlockSimpleCardsFragment on ElementInterface {
    id
    typeHandle
    sectionTitle: titleGeneral
    sectionSummary: summary
    cards: simpleCards {
        ... on simpleCards_internalServiceOrResource_BlockType {
            id
            typeHandle
            contentLink {
                id
                uri
                slug
                title
                summary
                externalResourceUrl
            }
        }
        ... on simpleCards_externalServiceOrResource_BlockType {
            id
            typeHandle
            title: titleGeneral
            summary
            externalLink
        }
    }
}
fragment BlockCallToActionFragment on ElementInterface {
    id
    typeHandle
    callToAction {
        ... on callToAction_callToAction_BlockType {
            id
            titleCta
            summary
            icon
            buttonText
            buttonUrl: buttonLink
            backgroundColor
        }
    }
}
fragment BlockFormFragment on ElementInterface {
    id
    form
    typeHandle
    sectionTitle: titleGeneral
    sectionSummary: summary
}
fragment BlockImpactNumberCardsFragment on ElementInterface {
    id
    typehandle
    sectionSummary: summary
    sectionTitle: titleGeneral
    impactNumberCards {
        ... on impactNumberCards_impactNumberCard_BlockType {
            id
            title: titleGeneral
            text: description
            impactNumber
        }
    }
}
fragment MediaAsset on AssetInterface {
  dataId: id
  src: url(transform: "fullscreen")
  srcset(sizes: ["375", "960", "1280", "1920", "2560"])
  height(transform: "fullscreen")
  width(transform: "fullscreen")
  title
  focalPoint
  kind
  type: mimeType
  alt: altText
}
```
#### Using Digital Collections Content with IIIF
```
{
  "path": "dcp/using-digital-collections-content-with-iiif"
}
```
### Sample Data
```
{
  "data": {
    "entry": {
      "title": "Using Digital Collections Content with IIIF",
      "summary": "<p>The UCLA \nDigital Library Program preserves and provides access to local and \nglobal cultural heritage materials to support teaching, research, and \nexpanded use of these materials. Central to this mission is our \ncommitment to inclusive digital collections that encourage participation\n from researchers, students, and communities to make new connections and\n discoveries and to reshape historical narratives around them. To this \nend, we adopt and develop technologies that promote and enable sharing, \nreusing, and reframing the digital collections content that we steward. \nOne such technology, and the focus of this guide, is the <a href=\"https://iiif.io/\">International Image Interoperability Framework</a> (IIIF).</p>\n<p>IIIF (pronounced “triple-eye-eff”) is a set of open standards for publishing image and audiovisual content on the web as interoperable and portable\n resources. With IIIF, resources can be reused in new contexts and \nimported into IIIF-friendly tools to view, share, or re-contextualize \ndigital collections materials. The guide introduces some of the ways you\n can leverage IIIF when using the <a href=\"https://digital.library.ucla.edu\">UCLA Library Digital Collections</a>, including:</p>\n<ul>\n <li>Navigating rich viewing experiences for photographs, books and manuscripts, archival materials, and other image-based content</li>\n <li>Comparing images across collections and institutions</li>\n <li>Building digital exhibits</li>\n <li>Annotating images</li>\n <li>Embedding images in new contexts on the web</li>\n </ul>\n<p>If you \nhave any questions about or would like more information on reusing UCLA \nLibrary Digital Collections materials or IIIF, please contact \ndlp@library.ucla.edu.</p>\n<p>Note: Copyright laws may apply to materials within our collections, so remember to consult the UCLA Library <a href=\"https://digital.library.ucla.edu/copyright_and_collections\">copyright policies</a> when reusing images.</p>",
      "blocks": [
        {
          "id": "4699475",
          "typeHandle": "richText",
          "richText": "<p>\n The UCLA Library Digital Collections uses <a href=\"https://universalviewer.io/\">Universal Viewer</a>\n (UV) for displaying images and playing streaming audio and video. \nUniversal Viewer is a IIIF-compliant viewer which supports deep zoom of \nhigh-resolution images and allows you to pan, zoom, or rotate images, as\n well as navigate paginated resources, such as books, manuscripts, or \npamphlets.\n </p>\n<p>Zoom, pan, and rotate: Zoom and rotate buttons are located in the top left of the viewer. You can zoom in (+) or out (-)\n and rotate the image (⟳) in 90-degree increments. If you zoom in closer\n than 100%, you can click in the viewing area and use your cursor to \nmove the image and pan horizontally and vertically.</p>\n<figure>\n <img alt=\"A GIF demonstrating the zoom, rotate, and pan functions on a page image from an autograph album\" class=\"static-page__image static-page__image--ursus\" src=\"https://digital.library.ucla.edu/assets/static/ucla_iiif_uv-zoom-35c05b49ad8cfcc2da22e4afa25289bdff90b2ee8aaace1dd578f8a31f17a720.gif\" /><figcaption class=\"static-page_fig-caption--ursus\"><a href=\"https://digital.library.ucla.edu/catalog/ark:/21198/n12k6g\" class=\"ur-link\">Autograph album no. 4</a>, from <a href=\"https://digital.library.ucla.edu/catalog/ark:/21198/n1t31k\" class=\"ur-link\">Five\n autograph albums belonging to nurse E.F. Raynes Plante and signed by \nsoldiers recuperating at the Red Cross Hospital at 6 Third Avenue, Hove,\n Sussex, England, 1914-1943, bulk 1914-1918</a>, UCLA Library Digital Collections.</figcaption>\n </figure>\n<p>Viewing mode: The view mode\n icons in the upper right-hand corner of the viewer allow you to toggle \nbetween viewing modes: a single image, a book view with facing pages \n(for paginated items), or a gallery view (when there are multiple \nimages).</p>\n<figure><img alt=\"A GIF demonstrating the different view modes.\" src=\"https://digital.library.ucla.edu/assets/static/ucla_iiif_uv-views-d7c6c0167b2743201e26db39a2cf3dc230c7641f01bf8029d0784a4eb89742dd.gif\" /></figure>\n<p>Navigation of paginated objects: The Contents\n panel (on the left side of the viewer) displays thumbnail images of \neach image in sequence. You can browse the thumbnails to select specific\n pages of a resource. You can minimize the Contents panel using the double arrow (&lt;&lt;) on the panel’s top right side. The page navigation\n icons located in the center of the top bar of the viewer also allow you\n to page through an item, jump to the first or last image, or choose a \nspecific image in the sequence.</p>\n<figure><img alt=\"A GIF demonstrating navigation of autograph album pages via thumbnail images in the UV “Contents” panel.\" src=\"https://digital.library.ucla.edu/assets/static/ucla_iiif_uv-contents-e26d75cdcec513d56db0922b0a10e2810106307b17adeb0ada28c11c66a570f1.gif\" /></figure>\n<p>Full screen: Clicking on the frame icon in the lower right-hand corner will pop the viewer out of the webpage for a full screen viewing experience.</p>\n<figure><img alt=\"Screenshot of an album displayed on Universal Viewer frame icon circled in red on the lower righhand corner of the screen.\" src=\"https://digital.library.ucla.edu/assets/static/ucla_iiif_uv-fullscreen-5cc0c030d3a7866bc4dad50344fdce52db6d0a8a4686a4890e6cf84efb535122.png\" /></figure>\n<p>Download images:\n The download icon in the lower left-hand corner gives you the option to\n download the image displayed in the main viewing area. After clicking \non the download icon, a white download menu will appear. Click on the \n“Download” button to open the image in a new tab in your web browser. \nYou can then download the image using your browser’s Save command. The \nURL for the image can also be copied and used in new contexts, which is \ncovered in the “Reusing IIIF Images” section below.</p>\n<figure><img alt=\"Left screenshot displays an album page displayed on Universal Viewer with the download icon circled in red at the bottom left of the screen. Right screenshot displays the download menu that appears after clicking on the icon.\" src=\"https://digital.library.ucla.edu/assets/static/ucla_iiif_download-images-32df7f7351097c3565afb320116fac7a19aa31f5389a14eabe49f72bfde200bc.png\" /></figure>",
          "sectionTitle": "A Rich Viewing Experience"
        },
        {
          "id": "4699476",
          "typeHandle": "richText",
          "richText": "<p>Since IIIF \ncontent is interoperable and portable, you can easily compare images \nfrom different collections, or even from different institutions, by \nimporting images into a IIIF-enabled viewer that supports comparison, \nsuch as the web-based <a href=\"https://projectmirador.org/\">Mirador viewer</a>.</p>\n<p>In order to import IIIF resources into other IIIF-enabled viewers or tools, you’ll need the item’s <a href=\"https://iiif.io/guides/using_iiif_resources/#what-is-a-iiif-manifest\">IIIF Manifest</a>.\n A IIIF Manifest is a JSON-formatted document that contains all the \ninformation about the image (or images in the case of paginated objects)\n along with information on how the image(s) should be presented inside a\n viewer. Luckily, you do not need to be able to read or understand a IIIF Manifest\n to make use of it! Each IIIF Manifest represents a discrete resource, \nsuch as a photograph or a newspaper issue with multiple pages.</p>\n<p>To use the IIIF Manifest, you first need to locate the IIIF Manifest URL\n for the resources that you wish to compare. For resources in the UCLA \nLibrary Digital Collections portal, you will find the IIIF Manifest URL \nin the “Find this Item” section of the resource’s item page.</p>\n<figure><img alt=\"Screenshot of the - Find This Item - section from the item record for the mural Our People.\" src=\"https://digital.library.ucla.edu/assets/static/ucla_iiif_manifest-url-f68b66fd346ba5ac8168f711a88c007edfd42939226331e46cce08a5e2e2786b.png\" /></figure>\n<p> To copy the IIIF Manifest URL, right click the IIIF logo </p><figure><img alt=\"iiif logo icon\" width=\"20\" src=\"https://digital.library.ucla.edu/assets/static/ucla_iiif_logo-e1dadb54901efd6d8b7486330ccb3d3f6fba48b6831f4709c8c883024c1d1417.png\" /></figure>\n<p> and select “Copy Link.” Clicking on the IIIF logo will open the IIIF Manifest in a new tab in your browser.</p>\n<p>A IIIF Manifest URL from our collections will look something like this: <a href=\"https://ingest.iiif.library.ucla.edu/ark%3A%2F21198%2Fzz0025q3sx/manifest\" target=\"_blank\" rel=\"noreferrer noopener\">https://ingest.iiif.library.ucla.edu/ark%3A%2F21198%2Fzz0025q3sx/manifest</a></p>\n<p>Once you \nhave your IIIF Manifest URLs, you can import the IIIF-enabled content to\n Mirador or other IIIF-friendly viewers and tools. Try it out with UCLA \nLibrary’s <a href=\"https://iiif.library.ucla.edu/viewers/mirador/\">Mirador</a> viewer following these steps:</p>\n<p> </p>\n<ul>\n <li>\n Step 1: Open the UCLA Library <a href=\"https://iiif.library.ucla.edu/viewers/mirador/\">Mirador</a> viewer. Copy the IIIF Manifest URL for one of the resources that you would like to compare, for example <a href=\"https://digital.library.ucla.edu/catalog/ark:/21198/zz0025q3sx\">the mural \"Our People\"</a> from the <a href=\"https://digital.library.ucla.edu/catalog/ark:/21198/zz001ndq5p\">Nancy Tovar Murals of East LA Collection</a>.\n </li>\n\n <li>\n Step 2: Click on the blue \" + Start Here \" button in the top left corner.\n </li>\n\n <li>\n Step 3: Click on the blue\n \" + Add Resource \" button at the bottom right corner of the page and \npaste the IIIF Manifest URL into the text box. Click \"Add.\" The item \nshould now appear in the list of available IIIF resources. Click on the \nresource you just added to open it in Mirador.\n </li>\n\n <li><img alt=\"A GIF demonstrating how to import a IIIF Manifest into Mirador.\" src=\"https://digital.library.ucla.edu/assets/static/ucla_iiif_import-manifest-0d738e91e2356f15258ec49408ab83f20fb6688be14d57a1883d3f03a30aa319.gif\" /></li>\n\n <li>\n Step 4: Copy the IIIF Manifest URL for the second resource that you would like to compare, for example a <a href=\"https://digital.library.ucla.edu/catalog/ark:/21198/zz0025nnnp\">the mural \"Untitled\" by El Congreso de Artistas Cosmicos de las Americas de San Diego</a>\n from the same collection. Select the blue \" + \" button in the top left \ncorner. Click the \" + Add Resource \" button to import this IIIF \nresource. You can add more items to the list of resources and compare \nmultiple images side-by-side in the Mirador viewer.\n </li>\n\n <li><img alt=\"A GIF demonstrating how to open two different images in the Mirador viewer.\" src=\"https://digital.library.ucla.edu/assets/static/ucla_iiif_open-2-images-5781dd022cf3a9596f3648619456835026474b77609295a5389da74effd7e394.gif\" /></li>\n </ul>",
          "sectionTitle": "Compare Images"
        },
        {
          "id": "4699477",
          "typeHandle": "richText",
          "richText": "<p>There is no \nunified search for IIIF resources, but many institutions across the \nglobe have guides for finding IIIF resources within their digital \ncollections. For a list of these resources, visit the IIIF’s <a href=\"https://iiif.io/guides/finding_resources/\" target=\"_blank\" rel=\"noreferrer noopener\">Guides to finding IIIF resources</a> page.</p>\n<p><a href=\"https://seige.digital/en/detektiiif/\">detektIIIF</a>\n is a browser extension for Chrome and Firefox that detects IIIF \nresources (manifests, images, and collections) in websites. It allows \nyou to collect IIIF manifests in a basket and send them to any \ncompatible IIIF application.</p>\n<figure><img alt=\"Screenshot of detekt iiif selecting a basket\" src=\"https://digital.library.ucla.edu/assets/static/ucla_iiif_detektiiif-0452505f2b9ca516d5a3125f52430cb3b5403255b710998a7824f1c60d29ff06.jpg\" /></figure>",
          "sectionTitle": "Discover and Collect IIIF Resources"
        },
        {
          "id": "4699478",
          "typeHandle": "richText",
          "richText": "<p>With IIIF Manifests, you can also build your own digital exhibits using items from the <a href=\"https://digital.library.ucla.edu\">UCLA Library Digital Collections</a>.\n Exhibits can be used to create a narrative around digital resources, \nrecontextualize items in the collections, or highlight a particular \nhistory or experience using primary sources from one or more \ninstitutional digital collections. Thanks to the efforts of the IIIF \ncommunity, there are a number of IIIF-friendly tools that allow you to \ncreate exhibits using IIIF, such as <a href=\"https://minicomp.github.io/wax/\">Wax</a>, <a href=\"https://exhibit.so/\">Exhibit.so</a>, <a href=\"https://www.cogapp.com/storiiies\">Storiiies</a>, and <a href=\"https://collectionbuilder.github.io\">Collection Builder</a>.</p>\n<p><a href=\"https://exhibit.so/\">Exhibit.so</a>,\n a browser-based IIIF storytelling application, allows you to build \nexhibits using IIIF Manifests with just a few clicks. Exhibits made with\n Exhibit.so can be shared via a URL or can be embedded into any web page\n using HTML. See the exhibit <a href=\"https://www.exhibit.so/exhibits/zgUYUqaUgin5g7oHnhic\">“Eadweard Muybridge's Animal Locomotion.”</a> To create your own exhibit, follow the Exhibit.so’s <a href=\"https://exhibit.so/docs/creating-an-exhibit\">Creating an Exhibit guide</a>.</p>",
          "sectionTitle": "Build Your Own Digital Exhibit"
        },
        {
          "id": "4699479",
          "typeHandle": "richText",
          "richText": "<p>IIIF also \nsupports web annotation of images using the W3C Web Annotation Model. \nAnnotating images requires connecting a dedicated annotation server to a\n viewing interface, however there are a few IIIF-friendly tools that \nsupport annotation through a built-in annotation environment, such as <a href=\"https://annonatate.herokuapp.com\">Annonatate</a> or <a href=\"https://recogito.pelagios.org/\">Recogito</a>.\n The Mirador viewer has an Annotation plugin, which does require a \ndedicated annotation server to store annotations, but you can try out \nthe annotation feature using the <a href=\"https://mirador-annotations.netlify.app/\">Mirador Annotations demo</a>.\n Try importing a resource into the Annotations demo using a IIIF \nManifest URL and annotate some images using the annotation tools \nprovided.</p>\n<figure><img alt=\"Screenshot of an annotation on Vincent Van Gogh’s self-portrait in the Mirador viewer.\" src=\"https://digital.library.ucla.edu/assets/static/ucla_iiif_annotation-701f242ed56bd303e4a95f3877ab74bc3ac2216df35ecbb6655e202894def3e6.png\" /></figure>",
          "sectionTitle": "Annotate Images"
        },
        {
          "id": "4699480",
          "typeHandle": "richText",
          "richText": "<p>There are a\n variety of IIIF-enabled tools that you can use to work with IIIF \nresources in addition to the tools mentioned above. Listed here are just\n a few, but you can explore more options through <a href=\"https://github.com/IIIF/awesome-iiif\">IIIF Awesome’s</a> lists of <a href=\"https://github.com/IIIF/awesome-iiif#image-viewers\">Image Viewers</a> and <a href=\"https://github.com/IIIF/awesome-iiif#exhibition-and-guided-viewing-tools\">Exhibition and Guided Viewing Tools</a>, or on the IIIF website’s <a href=\"https://iiif.io/get-started/#end-users\">“Resources for end users”</a>.</p>\n<ul>\n <li><a href=\"https://readcoop.eu/transkribus/\">Tranksribus</a>\n is a comprehensive platform for the digitisation, AI-powered text \nrecognition, transcription and searching of historical documents – from \nany place, any time, and in any language.</li>\n\n <li><a href=\"https://recogito.pelagios.org/\">Recogito</a>\n supports annotation of entities such as people, places, and \nrelationships in text and image documents that can be exported for use \nin other data applications.</li>\n\n <li><a href=\"https://storiiies.cogapp.com/\">Storiiies</a> is a web platform for creating digital stories around a single IIIF resource.</li>\n\n <li><a href=\"http://codh.rois.ac.jp/software/iiif-curation-viewer/demo/\">IIIF Curation Viewer</a>\n is an image viewer compliant with IIIF standards. In addition to zoom \nand page-view capabilities, it offers a light box feature that allows \nusers to cut and curate parts of images from multiple IIIF objects.</li>\n </ul>",
          "sectionTitle": "More IIIF-Friendly Tools and Viewers"
        },
        {
          "id": "4699481",
          "typeHandle": "richText",
          "richText": "<p>IIIF also supports transformation and embedding of image resources without the use of a IIIF Manifest in a dedicated viewer. A IIIF-enabled image, or even regions of that image, can be embedded in numerous contexts such as web pages, presentation slides, social media, and teaching and learning materials. In this way, you can easily share curated and transformed content in new contexts across the web using the IIIF image URL.</p>",
          "sectionTitle": "Use and Transform IIIF Images"
        },
        {
          "id": "4699482",
          "typeHandle": "richText",
          "richText": "<p>Using or transforming a IIIF image resource requires the image’s IIIF image URL.\n IIIF image URLs are used in IIIF Manifests to reference the image files\n that make up the IIIF resource represented by the Manifest, such as a \nphotograph or the individual page images of a book. Finding the IIIF \nimage URLs for a resource once required a deeper look within a IIIF \nManifest, but now there are tools, such as the <a href=\"https://seige.digital/en/detektiiif/\" target=\"_blank\" rel=\"noreferrer noopener\">detekIIIF</a>\n browser plugin mentioned above and the Universal Viewer’s download \noption, that will allow you to find the IIIF image URL for an image in \norder to embed or transform an image. </p>\n<p>IIIF image URLs follow a standard syntax and contain parameters at the end that can be edited to transform an image:<br />{scheme}://{server}{/prefix}/{identifier}/{region}/{size}/{rotation}/{quality}.{format}</p>\n<p> Here is an example IIIF image URL for a <a href=\"https://digital.library.ucla.edu/catalog/ark:/13030/hb300005c2\">photograph of the political activist and philosopher, Angela Davis</a>:<br /></p><figure><img src=\"https://iiif.library.ucla.edu/iiif/2/ark%3A%2F13030%2Fhb300005c2/full/3072,/0/default.jpg\" alt=\"\" /></figure>\n<p>Let’s take a look at a IIIF image URL in a IIIF Manifest. The <a href=\"https://ingest.iiif.library.ucla.edu/ark%3A%2F13030%2Fhb300005c2/manifest?_ga=2.43933285.1578987917.1661118954-1130329856.1655829556\">IIIF Manifest for the Angela Davis image</a> contains the IIIF image URL in the “resource.@id” property (circled in red).</p>\n<figure><img alt=\"Screenshot of the IIIF image URL in the resource at id property\" src=\"https://digital.library.ucla.edu/assets/static/ucla_iiif_manifest-properties-10631d30338af49dfc09085b513956a2e59c123159658e3050ef5d3f7876fb81.png\" /></figure>\n<p>There is a lot of information in a IIIF Manifest, so the image URL can be tricky to find. Tip: Use your browser’s “Find” or “Search page” function (Ctrl + F, etc.) to look for “.jpg” in the Manifest when you are viewing a IIIF Manifest.</p>\n<p>Of course,\n if you are looking at a Manifest with a lot of images, such as for a \nbook with tens or hundreds of page images, it can be difficult to find \nthe IIIF image URL for a specific image. Luckily, the IIIF Community has\n developed some wonderful tools to help you locate IIIF image URLs \neasily. The easiest way to find a IIIF image URL in the UCLA Library \nDigital Collections is to use the “Download” option for the image you \nwould like to use. See the “Download images” section above for details.</p>\n<p>Another useful tool is the <a href=\"https://www.lizmfischer.com/iiif-tools/manifest\" target=\"_blank\" rel=\"noreferrer noopener\">IIIF Manifest Explorer</a>\n by Liz Fischer. This tool will display all of the images from a IIIF \nManifest and their corresponding IIIF image URLs as a browsable list. \nJust input a IIIF Manifest URL to generate the list of images. From the \nlinks available, choose the “Direct image URL” option for the IIIF image\n URL as highlighted in the screenshot below.</p>\n<figure><img alt=\"Screenshot of the IIIF image URL in the resource at id property\" src=\"https://digital.library.ucla.edu/assets/static/ucla_iiif_manifest-explorer-ac24df665668593f73eeb1e67334eb5e09bf50a3d6627cfb7372412893eaac57.png\" /></figure>\n<p>The \ndetektIIIF browser plugin discussed above is also an easy way to find \nIIIF images URLs that are present on your current web page.</p>\n<p>Now that \nyou can find your IIIF image URLs, you are ready to transform your \nimages. Some of the transformations you can achieve using only the IIIF \nimage URL include adjusting the region (cropping), adjusting the size or\n rotation, and adjusting the image quality.</p>",
          "sectionTitle": "The IIIF Image URL"
        },
        {
          "id": "4699483",
          "typeHandle": "richText",
          "richText": "<p>IIIF images can be cropped by adjusting the region parameter of a IIIF image URL:<br />{scheme}://{server}{/prefix}/{identifier}/{region}/{size}/{rotation}/{quality}.{format}</p>\n<p>The \ndefault value of a region is “full” – meaning the full image. You can \nchange this value directly in the URL to a specific pixel region defined\n by x, y, height, and width.</p>\n<figure><img alt=\"\" src=\"https://digital.library.ucla.edu/assets/static/ucla_iiif_image-region-8ed03dcfc3336a091094be1a226724abd005d137f8b78bbb1328a687247322a0.gif\" /></figure>\n<p>Guessing at and inputting the pixel dimension for a cropped region isn’t ideal, but you can use tools such as the <a href=\"https://ncsu-libraries.github.io/iiif-crop-tool/\" target=\"_blank\" rel=\"noreferrer noopener\">NCSU Libraries Cropping Tool</a> to crop your images. You will need to provide a IIIF image URL, such as this one from <a href=\"https://digital.library.ucla.edu/catalog/ark:/21198/n12k6g\">E.F. Raynes Plante Autograph album No. 4</a>,\n and drag the cropping box to enclose the region you need. The Cropping \nTool will generate an updated IIIF image URL that you copy for use in \nanother context. Note that as you change the selected area and zoom in \nand out, the URL in the left-hand column also changes. If you paste this\n new URL into your browser, you will see the cropped version of your \nimage.</p>\n<figure><img alt=\"\" src=\"https://digital.library.ucla.edu/assets/static/ucla_iiif_crop-tool-9b494d8635cf3ccb01c1651281146fba3587c79266fd1433ea97def4e98b0713.png\" /></figure>",
          "sectionTitle": "Crop Images with the IIIF Image URL"
        },
        {
          "id": "4699484",
          "typeHandle": "richText",
          "richText": "<p>Images can also be resized and rotated by editing the IIIF image URL size and rotation parameters:<br />{scheme}://{server}{/prefix}/{identifier}/{region}/{size}/{rotation}/{quality}.{format}</p>\n<p>For example:<br /></p>\n<figure><img src=\"https://iiif.library.ucla.edu/iiif/2/ark%3A%2F21198%2Fn12k6g%2F5x359j7r/full/full/0/default.jpg\" alt=\"\" /></figure>\n<ul>\n <li>\n <p>When an \nimage is not scaled (resized) the parameter value is “full.” An image \ncan be resized by changing the value in the URL to the desired width \n(w,) or height (,h) in pixels, for example:</p>\n\n <p>Setting the exact width of the image to 300 px:<br />.../full/300,/0/default.jpg</p>\n\n <p>Or setting the exact height of the image to 500 px:<br />.../full/,500/0/default.jpg</p>\n\n <p>The size can also be expressed as a percentage, for example 50% of the original size:<br />.../full/pct:50/0/default.jpg</p>\n\n <p>For more information on resizing IIIF images using the URL parameters, see the <a href=\"https://iiif.io/api/image/2.0/#size\" target=\"_blank\" rel=\"noreferrer noopener\">IIIF Image API Size Parameter documentation</a>.</p>\n\n <p>You can \nrotate the image by changing the rotation value anywhere from 0 to 360 \ndegrees. For example, an image rotated 180 degrees (halfway)::<br />.../full/&gt;180/default.jpg</p>\n\n <p>For more information on rotating IIIF images using the URL parameters, see the <a href=\"https://iiif.io/api/image/2.0/#rotation\" target=\"_blank\" rel=\"noreferrer noopener\">IIIF Image API Rotation Parameter documentation</a>.</p>\n\n <img alt=\"Screenshot of image shown upsidedown\" src=\"https://digital.library.ucla.edu/assets/static/ucla_iiif_rotated-image-39558fafd8a3e258f1029ed32f7e8f3ff56df968cee2b30b352a4e3b48228a0c.png\" />\n </li>\n </ul>",
          "sectionTitle": "Resize and Rotate Images with the IIIF URL"
        },
        {
          "id": "4699485",
          "typeHandle": "richText",
          "richText": "<p>IIIF also allows you to change the image “quality” using the IIIF image parameters. The quality parameter determines whether the image is delivered in color, grayscale, or black and white. For example, to render a color image in black and white, change the quality parameter from “default” or “color” to “bitonal”. Note that images originally in greyscale and black and white cannot be rendered in color.<br /></p>\n\n\n\n\n\n<figure><img src=\"https://iiif.library.ucla.edu/iiif/2/ark%3A%2F21198%2Fn12k6g%2F5x359j7r/full/full/0/bitonal.jpg\" alt=\"\" /></figure>\n<p> To generate an image in grayscale, set the parameter to “gray”:<br /></p><figure><img src=\"https://iiif.library.ucla.edu/iiif/2/ark%3A%2F21198%2Fn12k6g%2F5x359j7r/full/full/0/gray.jpg\" alt=\"\" /></figure>\n<figure><img alt=\"Screenshot of image shown in grayscale\" src=\"https://digital.library.ucla.edu/assets/static/ucla_iiif_grayscale-image-48c59d2aa761deb967e66b03bd666c996850d2fdba515ff7ef496840f85cd179.png\" /></figure>\n<p>If you want to experiment with adjusting the IIIF image URL parameters, try the <a href=\"https://www.learniiif.org/image-api/playground.html\" target=\"_blank\" rel=\"noreferrer noopener\">IIIF Image API Playground</a>.</p>",
          "sectionTitle": "Adjust the Image Quality with the IIIF Image URL"
        },
        {
          "id": "4699486",
          "typeHandle": "richText",
          "richText": "<p>Once you \nhave a IIIF image URL and have transformed it to meet your needs, you \ncan share or embed the resulting image just like you would any other \nimage where you can use a direct image URL. For example:</p>\n<ul>\n <li>Add the image to a Google slide using the “Insert image from web” option</li>\n <li>Include the image in a web page using the HTML &lt;img&gt; tag</li>\n <li>Share the image URL on social media, via email, etc.</li>\n </ul>",
          "sectionTitle": "Embed Images in New Contexts"
        }
      ]
    }
  }
}
```

#### About Page
```
{
  "path": "dcp/about"
}
```
### Sample Data
```
{
  "data": {
    "entry": {
      "title": "About",
      "summary": null,
      "blocks": [
        {
          "id": "4699612",
          "typeHandle": "bannerFeatured",
          "sectionTitle": null,
          "content": [
            {
              "id": "4699613",
              "image": [
                {
                  "id": "4699552",
                  "src": "https://static.library.ucla.edu/craftassetstest/images/_fullscreen/00e56af41734ca6e0e81efcccd23e5e5c982751c.png",
                  "height": 1706,
                  "width": 2560,
                  "srcset": "https://static.library.ucla.edu/craftassetstest/images/_375xAUTO_crop_center-center_none/00e56af41734ca6e0e81efcccd23e5e5c982751c.png 375w, https://static.library.ucla.edu/craftassetstest/images/_960xAUTO_crop_center-center_none/00e56af41734ca6e0e81efcccd23e5e5c982751c.png 960w, https://static.library.ucla.edu/craftassetstest/images/_1280xAUTO_crop_center-center_none/00e56af41734ca6e0e81efcccd23e5e5c982751c.png 1280w, https://static.library.ucla.edu/craftassetstest/images/_1920xAUTO_crop_center-center_none/00e56af41734ca6e0e81efcccd23e5e5c982751c.png 1920w, https://static.library.ucla.edu/craftassetstest/images/_2560xAUTO_crop_center-center_none/00e56af41734ca6e0e81efcccd23e5e5c982751c.png 2560w",
                  "alt": "instructor pointing at something",
                  "focalPoint": [
                    0.5,
                    0.5
                  ]
                }
              ],
              "title": "Our Mission",
              "summary": "<p>The UCLA Digital Library Program works collaboratively within the UCLA \nLibrary, across campus, and with a broad range of partners to preserve \nand provide enhanced access to local and global cultural heritage \nmaterials in support of the University’s teaching, learning, research \nand service mission.\n <br />\n <br />\n UCLA Digital Library Collections follow ethical and inclusive \napproaches to descriptive practices as outlined in UCLA Library’s <a class=\"ur-link\" target=\"_blank\" href=\"https://www.library.ucla.edu/about/policies/ethical-description/\" rel=\"noreferrer noopener\">Policy on Ethical Description</a>.\n </p>",
              "alignment": "left",
              "byline1": null,
              "byline2": null,
              "to": null,
              "category": null,
              "contentType": "collection"
            }
          ]
        },
        {
          "id": "4699614",
          "typeHandle": "bannerFeatured",
          "sectionTitle": null,
          "content": [
            {
              "id": "4699615",
              "image": [
                {
                  "id": "4699561",
                  "src": "https://static.library.ucla.edu/craftassetstest/images/_fullscreen/288597639bb0677f57a2e7f4144b1b73ad3d9bfa.png",
                  "height": 2045,
                  "width": 2560,
                  "srcset": "https://static.library.ucla.edu/craftassetstest/images/_375xAUTO_crop_center-center_none/288597639bb0677f57a2e7f4144b1b73ad3d9bfa.png 375w, https://static.library.ucla.edu/craftassetstest/images/_960xAUTO_crop_center-center_none/288597639bb0677f57a2e7f4144b1b73ad3d9bfa.png 960w, https://static.library.ucla.edu/craftassetstest/images/_1280xAUTO_crop_center-center_none/288597639bb0677f57a2e7f4144b1b73ad3d9bfa.png 1280w, https://static.library.ucla.edu/craftassetstest/images/_1920xAUTO_crop_center-center_none/288597639bb0677f57a2e7f4144b1b73ad3d9bfa.png 1920w, https://static.library.ucla.edu/craftassetstest/images/_2560xAUTO_crop_center-center_none/288597639bb0677f57a2e7f4144b1b73ad3d9bfa.png 2560w",
                  "alt": "exterior of powell library",
                  "focalPoint": [
                    0.5,
                    0.5
                  ]
                }
              ],
              "title": "About UCLA Library",
              "summary": "<p>The library system of the University of California, Los Angeles, is one of the largest academic research libraries in North America, with a collection of over twelve million books and 100,000 serials. The UCLA Library System is spread over 12 libraries, 12 other archives, reading rooms, research centers and the Southern Regional Library Facility, which serves as a remote storage facility for southern UC campuses. It is among the ten largest academic research library systems in the United States, and its annual budget allocates $10 million for the procurement of digital and print material.[2] It is a Federal Depository Library, California State Depository Library, and United Nations Depository Library.</p>",
              "alignment": "right",
              "byline1": null,
              "byline2": null,
              "to": null,
              "category": null,
              "contentType": "collection"
            }
          ]
        },
        {
          "id": "4699616",
          "typeHandle": "bannerFeatured",
          "sectionTitle": null,
          "content": [
            {
              "id": "4699617",
              "image": [
                {
                  "id": "4699593",
                  "src": "https://static.library.ucla.edu/craftassetstest/images/_fullscreen/8643f89fa9335690ba2e994c5997dad811436c03.png",
                  "height": 1024,
                  "width": 2560,
                  "srcset": "https://static.library.ucla.edu/craftassetstest/images/_375xAUTO_crop_center-center_none/8643f89fa9335690ba2e994c5997dad811436c03.png 375w, https://static.library.ucla.edu/craftassetstest/images/_960xAUTO_crop_center-center_none/8643f89fa9335690ba2e994c5997dad811436c03.png 960w, https://static.library.ucla.edu/craftassetstest/images/_1280xAUTO_crop_center-center_none/8643f89fa9335690ba2e994c5997dad811436c03.png 1280w, https://static.library.ucla.edu/craftassetstest/images/_1920xAUTO_crop_center-center_none/8643f89fa9335690ba2e994c5997dad811436c03.png 1920w, https://static.library.ucla.edu/craftassetstest/images/_2560xAUTO_crop_center-center_none/8643f89fa9335690ba2e994c5997dad811436c03.png 2560w",
                  "alt": "student",
                  "focalPoint": [
                    0.5,
                    0.5
                  ]
                }
              ],
              "title": "Have Other Questions",
              "summary": "<p>We're here to help. Chat with a librarian 24/7, schedule a research consultation or email us your quick questions.</p>",
              "alignment": "left",
              "byline1": null,
              "byline2": null,
              "to": "https://digital.library.ucla.edu/ursus_contact",
              "category": null,
              "contentType": "collection"
            }
          ]
        }
      ]
    }
  }
}
```