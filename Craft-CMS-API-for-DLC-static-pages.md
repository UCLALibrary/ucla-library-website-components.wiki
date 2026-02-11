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
Header:
Footer:
Static Pages: