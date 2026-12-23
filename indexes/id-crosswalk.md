# ID Crosswalk

This file connects the archive's ID systems so related records can be audited without relying on memory or search.

## ID Systems

| Prefix | Meaning | Canonical location |
| --- | --- | --- |
| `B-###` | Building / address record | `buildings/`, `database/buildings.yml`, `ARCHIVE_INDEX.md` |
| `BUS-###` | Business record | `businesses/`, `businesses/business-index.md`, `database/businesses.yml` |
| `P-###` | Person / family / organization record | `people/`, `people/people-index.md`, `database/people.yml` |
| `E-###` | Evidence item / claim support | `evidence/evidence-register.md`; detailed standalone evidence notes may also live under `evidence/` |
| `S-###` | Source record | `evidence/source-register.md` |
| `IMG-####` | Media/image metadata item | `media/photo-metadata-register.md` |
| `A-###` | Artifact record / physical artifact ID | `artifacts/images/README.md`, `media/photo-metadata-register.md` |
| `SM-###` | Sanborn map register item | `maps/sanborn-map-register.md` |

## Artifact and Image Crosswalk

| Artifact / media | Repository file | Evidence | Source | Building | Business | People |
| --- | --- | --- | --- | --- | --- | --- |
| `A-001` / `IMG-0001` New Kwality Cafe matchbook | `artifacts/images/A-001-new-kwality-cafe-matchbook.jpg` | `E-002` | `S-002` | `B-001` 503 Main | `BUS-002` New Kwality Cafe | `P-003` J. Jager |
| `A-002` / `IMG-0002` Larry's Kwality Cafe matchcover | `artifacts/images/A-002-larrys-kwality-cafe-matchcover.jpg` | `E-003` | `S-003` | `B-001` 503 Main | `BUS-003` Larry's Kwality Cafe | `P-004` Larry |
| `IMG-0003` Thebeerchaser 505 Tavern comment screenshot | `media/screenshots/thebeerchaser-505-tavern-comment-2021.png` pending upload | `E-013` | `S-009` | `B-002` 505 Main | `BUS-005` 505 Tavern | Pending / unidentified commenters |
| `IMG-0004` The Wheel at 503 / 505 Tavern adjacent metadata | External / Time Capsule Maps metadata | `E-015` | `S-010` | `B-001`, `B-002` | `BUS-004`, `BUS-005` | Pending |
| `IMG-0005` 5th / McLoughlin / US99E / Main Street circa-1910 metadata | External / Time Capsule Maps metadata | `E-015`, `E-017` | `S-010` | `B-001`, `B-002`, `B-003` | Pending / contextual | Pending |
| `IMG-0044` Oregonian 25 Aug. 1908 Brightbill | `newspapers/oregonian/1908-503-main-missing-girl-oregonian.png` | `E-042` | `S-049` | `B-001` 503 Main | `BUS-078` Henry Brightbill's store | `P-034` Henry Brightbill |
| `IMG-0045` Oregonian 12 June 1937 Kwality for sale | `newspapers/oregonian/1937-kwality-cafe-for-sale-oregonian.png` | `E-043` | `S-050` | `B-001` by archive association | `BUS-001` Kwality Cafe | Pending |
| `IMG-0046` Oregonian 30 Nov. 1960 Wheel Cafe | `newspapers/oregonian/1960-wheel-cafe-oregonian.png` | `E-044` | `S-051` | `B-001` 5th and Main | `BUS-004` The Wheel / Wheel Cafe | Pending |
| `IMG-0047` Oregonian 2 Sept. 1967 fire | `newspapers/oregonian/1967-09-wheel-505-fire-oregonian.png` | `E-045` | `S-052` | `B-001`, `B-002`, `B-003` | `BUS-004`, `BUS-005`, `BUS-007`, `BUS-023` | Pending |
| `IMG-0048` Oregonian 8 Feb. 1976 505 Tavern classified | `newspapers/oregonian/1976-505-main-classified-oregonian.png` | `E-046` | `S-053` | `B-002` 505 Main | `BUS-005` 505 Tavern | Pending |
| `IMG-0049` Oregonian 18 Apr. 1983 Wheel Cafe crop | `newspapers/oregonian/1983-the-wheel-oregonian.png` | `E-047` | `S-054` | `B-001` | `BUS-004` | Pending |
| `IMG-0050` Oregonian 18 Apr. 1983 Wheel Cafe fuller page | `newspapers/oregonian/1983-wheel-cafe-oregonian.png` | `E-047` | `S-058` | `B-001` | `BUS-004` | Pending |
| `IMG-0051` Oregonian 25 Apr. 1985 lottery list | `newspapers/oregonian/1985-the-wheel-oregonian.png` | `E-048` | `S-055` | `B-001` 503 Main | `BUS-004` | Pending |
| `IMG-0052` Oregonian 21 Aug. 1985 Wiitanen / Wheel | `newspapers/oregonian/1985-08-the-wheel-oregonian-2.png` | `E-049` | `S-056` | `B-001` 503 Main | `BUS-004` | `P-007` Richard M. Wiitanen |
| `IMG-0053` Oregonian 27 Aug. 1985 Wiitanen / Wheel | `newspapers/oregonian/1985-08-the-wheel-oregonian.png` | `E-049` | `S-057` | `B-001` 503 Main | `BUS-004` | `P-007` Richard M. Wiitanen |

## Sanborn Map Crosswalk

| Map ID | Source | Repository file | Evidence / comparison | Buildings |
| --- | --- | --- | --- | --- |
| `SM-001` Sanborn key | `S-014` | `maps/sanborn/originals/sanborn key.pdf` | Supports interpretation of all Sanborn evidence | `B-001`, `B-002`, `B-003` |
| `SM-002` 1884 master map | `S-015` | `maps/sanborn/originals/1884-01- Master Map (5th).pdf` | `E-020`, `maps/sanborn-comparison-503-505-507.md` | `B-001`, `B-002`, `B-003` |
| `SM-003` 1888 Sanborn | `S-016` | `maps/sanborn/originals/1888-02 (5th).pdf` | `E-020`, `maps/sanborn-comparison-503-505-507.md` | `B-001`, `B-002`, `B-003` |
| `SM-004` 1890 Sanborn | `S-017` | `maps/sanborn/originals/1890-02 (5th).pdf` | `E-020`, `maps/sanborn-comparison-503-505-507.md` | `B-001`, `B-002`, `B-003` |
| `SM-005` 1892 Sanborn | `S-018` | `maps/sanborn/originals/1892-03 (5th).pdf` | `E-020`, `maps/sanborn-comparison-503-505-507.md` | `B-001`, `B-002`, `B-003` |
| `SM-006` 1900 Sanborn | `S-019` | `maps/sanborn/originals/1900-13 (5th).pdf` | `E-020`, `maps/sanborn-comparison-503-505-507.md` | `B-001`, `B-002`, `B-003` |
| `SM-007` 1911 Sanborn Sheet 22, Canemah | `S-020` | `maps/sanborn/originals/1911-22 (5th).pdf` | `E-020`, `maps/sanborn-comparison-503-505-507.md` | Geographic control only; visually confirmed not to cover the downtown 501/503/505/507 frontage |
| `SM-008` 1925 Sanborn | `S-021` | `maps/sanborn/originals/1925-6 (5th).pdf` | `E-020`, `evidence/sanborn-1925-1950-evidence.md` | `B-001`, `B-002`, `B-005`; separate 501 store, 503 restaurant, and 505 billiards/cigars uses established; tenants and continuity open |
| `SM-009` 1950 Sanborn | `S-022` | `maps/sanborn/originals/1950-6 (5th).pdf` | `E-020`, `E-102`, `evidence/sanborn-1925-1950-evidence.md` | `B-001`, `B-002`, `B-003` |
| Aerial photocompare 1929–2025 | `S-023` | `media/photos/aerials/` (`IMG-0006`–`IMG-0043`) | `E-021`, `evidence/aerial-5th-main-photocompare-series.md` | `B-001`, `B-002`, `B-003`; `OQ-005`, `OQ-023` |

## Building / Business Crosswalk

| Building | Primary related businesses | Important evidence / sources |
| --- | --- | --- |
| `B-001` 503 Main Street | `BUS-078` Brightbill; `BUS-019` Smith; `BUS-020` Hylton; `BUS-001`–`BUS-003` Kwality lineage; `BUS-004` Wheel; `BUS-018` White Rabbit / Black Ink | Unified chronology: `timelines/503-main.md`. `E-001`–`E-003`, `E-020`–`E-025`, `E-042`–`E-049`, `E-094`–`E-099`, `E-103`, `E-108`. **Do not attach `E-038` to 503.** Gates/Wolf assignment remains unresolved. |
| `B-002` 505 Main Street | `BUS-007` Harding catalog-photo context; `BUS-067` Young; `BUS-011`–`BUS-017`, `BUS-021`, `BUS-022`, plus `BUS-005`, `BUS-006`, `BUS-009`, `BUS-010`, `BUS-016` | Unified chronology: `timelines/505-main.md`. `S-148`/`E-133`/`IMG-0724` catalogs Harding at 505 in 1880/1880s but the pre-1906 number may be retrospective. `S-149`/`E-134`/`IMG-0725` visibly establishes Young at 505 in 1910. `S-150`/`E-135` adds a visually verified June 1920 exact-use anchor at 505½ Main; it is not construction proof. Includes distinct Farr (`BUS-013`) and Harr (`BUS-014`) records. Business operation, real-estate ownership and physical-building continuity remain separate. |
| `B-003` 507-511 Main Street / Harding Building | `BUS-007` Harding Drug Store; `BUS-008` Tony's Restaurant; `BUS-023` Dixon's Bakery/Pastry Shop; `BUS-026` W. W. Bradley; `BUS-027` H. P. Brightbill; `BUS-067` G. H. Young | `E-128` / `S-143` / `IMG-0714` directly places Harding at 511 in January 1911. `E-129`–`E-130` / `S-144`–`S-145` / `IMG-0715`–`IMG-0716` establish Dixon's at 509 in June 1964 and an unnamed 509 baking/coffee shop sale ad in December 1965. Present replacement dated **1968** by `S-063`; do not backdate that consolidated footprint. |
| `B-004` 527 Main Street / Swartz Building | Bailey & Price (1912; unmerged); Price Bros. `BUS-028` / Al Price `P-043` (1915) | `S-061` documents Bailey & Price in 1912; `E-107` / `S-120` documents Price Bros. at 527 in the 5 August 1915 directory and the same-issue incident report. No succession/identity bridge. `E-053`, `S-062`, `S-063` date the present **Swartz Building** to **1935**. |
| `B-005` 501 Main Street (historic / removed) | `BUS-045` A. J. Surber; `BUS-024` Palace Saloon; `BUS-025` Hunsaker & Taylor; 1925 store occupant unknown | Unified chronology: `timelines/501-main.md`. `E-020`, `E-021`, `E-054`–`E-056`, `E-094`, `E-096`, `E-097`, `E-103`, `E-104`, `E-108`, `E-121`, `E-122`. `E-151`–`E-153` refine Palace chronology, but only `E-104` directly prints Palace at 501; 1907/1909/June-1912 intersection/name context is not backfilled to the number. |
| `B-006` 513 Fifth Street (historic residence) | No business established | `E-106` / `S-118`: H. M. Templeton home, then occupied by M. D. Phillips and family in March 1912. Residential record only; no commercial/fire-cluster relation inferred. |
| `B-007` 107 Fifth Street | Tenant unresolved; Blacksmith use | `E-117` / `S-131`: exact ledger address/use; no named tenant inferred. |
| `B-008` 108 Fifth Street | `BUS-039` Scripture & May; later S. F. Scripture | `E-119`, `E-120`, `E-124`; `S-133`, `S-134`, `S-138`. No bridge to 110 Fifth, Fashion Stable or May & Washburn. |
| `B-009` 109 Fifth Street / Oregon City Laundry | `BUS-068`; Blakeslee and later Knoepel/Schofield chronology | `E-124`, `E-125`, `E-103`, `E-102`. Pre-fire plant destroyed July 1922; 1925 mapped laundry is later physical presence. |
| `B-010` 110 Fifth Street | Stable use; probable Scripture & May tenant reading only | `E-117` / `S-131`. Do not convert probable handwriting into a tenant fact. |
| `B-011` 519 Main Street | `BUS-029` Theroux; `BUS-073` Pantorium; temporary `BUS-068` laundry office | `E-107`, `E-120`, `E-103`. Temporary office is not production use. |
| `B-012` 526 Main Street | `BUS-032` Eddy's Dependable Store | `E-109` / `S-121`; one dated advertisement, proprietor/title unresolved. |
| `B-013` 617 Main / Beaver Building | `BUS-031`, `BUS-037`, `BUS-040` | `E-109`, `E-116`, `E-119`, `E-120`; dated occupants, not one-room succession. |
| `B-014` 619 Main / Andresen Building | `BUS-031` Electric Store/power offices | `E-119`, `E-120`; exact 1916–1917 address, earlier Andresen references not backdated. |
| `B-015` 516 Main Street | `BUS-079` B. J. Staats Hardware | `S-147` / `E-132` / `IMG-0723`: cataloged December 1919 snow photograph; address/date from institutional metadata, business fascia and sale signs visible. No closure/transfer/title inference. |

## Person / Business Crosswalk

| Person / entity | Related business or building | Notes |
| --- | --- | --- |
| `P-003` J. Jager | `BUS-002`, `B-001`, `A-001` / `IMG-0001` | Named proprietor on New Kwality Cafe matchbook. |
| `P-004` Larry | `BUS-003`, `B-001`, `A-002` / `IMG-0002` | Larry's Kwality Cafe name/person; surname unknown. |
| `P-005` Ray Hansen | `BUS-005`, `B-002` | Separate 505 Tavern history; distinct from Raye Grisham. Family history places him before Dick/Sheila's Brass Rail period; exact sale date pending. |
| `P-006` Raye LaFarlette / Raye Grisham | `BUS-004`, `B-001` | Same woman across surname change; grandmother; bought The Wheel at 503. The surname change is not a business transfer. No 505 tavern operator role. Supersedes older "Ray Grisham at 505" reading. |
| `P-007` Richard / Dick Wiitanen | `B-001`, `BUS-004`, `B-002`, `BUS-010` | Oregonian August 1985 names him owner of The Wheel Cafe **business** at 503. At 505, family history says Dick and Sheila **operated Brass Rail before owning the building**, then later purchased the **505 real estate** from Mrs. Nesmeth/Nemeth. They renamed the business 505 Tavern before selling it to their son Mitch. 2017 permit confirms continuing 505 property interest. Died November 2024; 505 then passed through his estate to Rodney and Mitch. |
| `P-008` Sheila Wiitanen | `B-001`, `B-002`, `BUS-010` | Daughter of Floyd and Raye. Operated Brass Rail at 505 with Dick before they owned the building; later co-purchased the 505 real estate from Mrs. Nesmeth/Nemeth. She and Dick renamed the business 505 Tavern before selling it to their son Mitch. Died 2014; Wiitanen property ownership continued through Dick's death in 2024. |
| `P-009` Willie | `B-002` | Bartender under Ray Hansen and later transition-era periods; full identity and exact employers still open. |
| `P-010` Victor | `BUS-004`, `B-001` | Restaurant manager in Raye Grisham's Wheel years and early Wiitanen years. |
| `P-011` Mitch / Mitchell (C.) Young | `BUS-005`, `BUS-009`, `B-002`, `E-004` | Same person as P-018; son of the Wiitanens. Acquired the already-named 505 Tavern in March 1991 and ran it through March 2004; not The Wheel. Do not claim he introduced or restored the name. Inherited 505 Main with Rodney from Dick's estate after Nov. 2024. |
| `P-012` Mike Berman | `BUS-005`, `B-002` | Told Commission he bought 505 Tavern in 2009; sold in 2017. |
| `P-013` Scott Forvilly | `BUS-006`, `B-002` | Purchased/reopened as Thirsty Duck in 2017. |
| `P-014` Rodney Young | `B-002`, archive steward | Inherited 505 Main with Mitchell Young from Dick Wiitanen's estate after Nov. 2024; co-owner through 505 LLC. |
| `P-018` Mitchell C. Young | `B-002`, `BUS-005` | Same person as P-011; legal/lease form of the name; 505 LLC managing member. Son of the Wiitanens; acquired the already-named 505 Tavern in March 1991. Inherited 505 with Rodney after Dick's death. |
| `P-034` Henry Brightbill | `BUS-078`, `B-001` | Merchant with a store at 503 Main in 1908 (`E-042`). |
| `P-019` Alin Guria | `B-002`, `BUS-006`, `E-018`, `S-011` | Current lessee and operating-business owner. Earlier Alan / dual-spelling wording was a project typo. Not a 505 real-estate owner. |
| `P-035` S. Wolf of Portland | `E-096`, `E-103`; `S-111`, `S-117`; `B-001`, `B-002`, `B-005` unresolved | Reported buyer of Harding's remainder and owner of the ignition building. Full identity, deed, land-versus-improvement ownership, and exact modern storefront remain unresolved; do not merge with other Wolf people/businesses. |
| `P-036` C. / C. E. Gates of Portland | `E-096`, `E-097`; `B-001`, `B-002`, `B-005` unresolved | Reported buyer of Fifth Street Restaurant location and owner/developer of the corner replacement. Full identity and modern footprint unresolved. |
| `P-020` Skyline Property Management | `B-002`, `E-018`, `S-011` | 2025 lease property manager / authorized agent. |
| `P-037` Joe Wilson | `BUS-024`, `B-005`, `E-104`, `S-118` | Palace Saloon liquor-license applicant at 501 Main in March 1912. No continuity/ownership inference. |
| `P-038` Hunsaker & Taylor | `BUS-025`, `B-005`, `E-104`, `S-119` | Printed partnership/style at 501 Main in October 1913; individual identities unresolved. |
| `P-039` H. M. Templeton | `B-006`, `E-106`, `S-118` | 513 Fifth resident in March 1912; wife's given name not printed. |
| `P-040` M. D. Phillips | `B-006`, `E-106`, `S-118` | Occupied the Templeton 513 Fifth home with family in March 1912. |
| `P-076` G. H. Young / George Young | `BUS-067`, `B-002`, `B-003`, `E-085`, `E-092`, `E-134`, `S-149`, `IMG-0725` | Young's Secondhand Store visibly at 505 in CCHS 1910 photograph; 1911 Harding-to-Willamette move; 507 Main in 1912/1914. Strong 505→507 sequence; exact move day, ownership and physical continuity unresolved. |
| `P-077`–`P-081` Blakeslee / Knoepel / Schofield records | `BUS-068`, `B-009`, `E-103`, `E-124`, `E-125` | Distinct dated Oregon City Laundry roles; no silent identity or ownership merger. |
| `P-082` S. F. Scripture / `P-083` L. E. May | `BUS-039`, `B-008` | Scripture & May at 108 Fifth; later May & Washburn identity/succession unproved. |
| `P-085`–`P-088` Schieremann / Ketchner / Blake / Gage-Blake conflict | `BUS-070`, `BUS-072`, `BUS-075`, `E-103` | July 1922 fire cluster; address and owner/operator conflicts preserved. |
| `P-089`–`P-091` Leland / Little / Timms | `BUS-076`, `BUS-077`, `E-126` | Distinct billiards identities/records; no 505 or fire-adjacent assignment. |
| `P-092` R. A. Junken | `BUS-070`, `E-097` | Contractor for Gates's August 1922 replacement; exact footprint unresolved. |
| `P-093` F. Champion | `BUS-073` | Pantorium owner at 416 Main in 1914; later continuity unproved. |
| `P-094` Carl R. Harr | `BUS-014`, `B-002`, `E-127`, `S-142` | Directly named with Harr's Recreation Center, 505 Main, in late 1948. Distinct from Edwin F. and Alice Farr; exact Farr-to-Harr transition remains open. |
| `P-095` B. J. Staats | `BUS-079`, `B-015`, `E-132`, `S-147`, `IMG-0723` | Name displayed on the cataloged December 1919 516 Main hardware storefront; initials and ownership remain unresolved. |

## Maintenance Rule

When a source, evidence item, media item, artifact, person, business, building, or map changes, update this crosswalk if the change affects an ID relationship.

## 30 August 2026 media reconciliation

| Media | Repository location | Connected records / limits |
| --- | --- | --- |
| `IMG-0711`–`IMG-0713` | `maps/images/` | `S-146` / `E-131`; undated Sanborn-style crops, exact sheets/editions unresolved; `B-001`–`B-003`. |
| `IMG-0714` | `newspapers/morning-enterprise/1911-01-10-george-harding-druggist-511-main-screenshot.png` | `S-143` / `E-128`; `BUS-007`, `P-001`, `B-003`. Legacy c.1915–1916 Courier filename superseded. |
| `IMG-0715` | `newspapers/oregonian/1965-12-05-509-main-baking-coffee-shop-for-sale.png` | `S-145` / `E-130`; unnamed 509 shop, no Dixon/sale inference; `B-003`. |
| `IMG-0716` | `newspapers/oregonian/1964-06-10-dixons-pastry-shop-509-main.png` | `S-144` / `E-129`; `BUS-023`, `B-003`. Legacy Amplifier/1949/519 labels superseded. |
| `IMG-0717`–`IMG-0721` | `records/directories/1915-1916-polk-oregon-city/` | Existing `S-132` / `E-118` FamilySearch directory page set. |
| `IMG-0722` | `media/photos/early-main-street/IMG-0722_tom-keene-cigar-sign-crop-reported-1908.jpg` | Tom Keene cigar-sign crop; no source/evidence/address claim; former filename's 1908 assertion remains unverified. |
| `IMG-0723` | `media/photos/early-main-street/IMG-0723_1919-12-516-main-bj-staats-hardware-snow.jpg` | `S-147` / `E-132`; `B-015`, `BUS-079`, `P-095`. Catalog metadata supplies 516 Main/December 1919/22 inches; image visibly supplies storefront and sale signs; rights unresolved. |
| `IMG-0724` | `media/photos/early-main-street/IMG-0724_1880-505-main-george-harding-drug-store.jpg` | `S-148` / `E-133`; `B-002`, `BUS-007`, `P-001`. CCHS supplies 505 and 1880/1880s wording; crop supplies visible Harding fascia but no number. Retrospective-address and continuity limits preserved. |
| `IMG-0725` | `media/photos/early-main-street/IMG-0725_1910-505-main-george-young-second-hand-store.jpg` | `S-149` / `E-134`; `B-002`, `B-003`, `BUS-067`, `P-076`. Image visibly shows 505/store name; CCHS supplies 1910 and George Young identification. Strong 505→507 sequence only. |

## 1915 Courier sheets73–100 batch

| ID | Connected records | Scope |
| --- | --- | --- |
| S-120 | E-107; IMG-0054 through IMG-0161; RL-042 | 108 preserved PDF scans; per-image manifest in newspaper batch folder. |
| E-107 | S-120; B-003; B-004; E-054; RL-042; RL-043; T-017; T-018 | 507/509/511/519/527 listings, Price Bros. incident and Fifth/Main/repaving coverage; no 503/505 occupancy inference. |
| BUS-026 / P-041 | E-107; S-120; B-003; T-017 | W. W. Bradley at 507; transfer and uninterrupted occupancy unproven. |
| BUS-027 / P-042 | E-107; S-120; B-003; OQ-027; T-017 | H. P. Brightbill at 509; unmerged with Henry Brightbill P-034. |
| BUS-007 / P-001 | E-107; S-120; B-003; T-017 | Geo. A. Harding's 1915 business number is 511, not a backdated 507 building label. |
| BUS-028 / P-043 | E-107; S-120; B-004; IMG-0058; IMG-0060; OQ-028; RL-033; T-017; T-018 | Price Bros. / Al Price; incident-to-527 is same-issue inference. No Bailey & Price merger. |
| BUS-029 / P-044 | E-107; S-120; T-017; RL-043 | F. F. Theroux at 519 on 5 August; building identity/move unresolved. |

## 1915 Courier sheets101–110 batch

| ID | Connected records | Scope |
| --- | --- | --- |
| S-121 | E-109; IMG-0162–IMG-0202; RL-042/RL-043 | Forty preserved PDFs plus alternate IIIF header; checkpoint110/123, pause before Dec2. |
| E-109 | S-121; E-054/E-107; T-019–T-021; B-003/B-004 address context | Dated507/509/511/519/527 confirmations,526/617 anchors, Mass opening and Fifth road-work report. |
| BUS-007 / P-001; BUS-026 / P-041; BUS-027 / P-042; BUS-029 / P-044 | E-109; S-121; T-020 | Harding511, Bradley507, Brightbill509, Theroux519 through Nov25; no identity/transfer proof. |
| BUS-028 | E-109; S-121; B-004; T-020 | Price Bros.527 through Nov25; priorAlPrice evidence remainsE-107. |
| BUS-030 / P-045 | E-109; S-121; T-019; RL-043 | Mass's Hotel and Restaurant in former Brunswick quarters; exact number/title unresolved. |
| BUS-031 | E-109; S-121; T-020; RL-043 | Electric Store / company at617 Main, Beaver Building; no buildingID assigned. |
| BUS-032 | E-109; S-121; T-020; RL-043 | Eddy's at526 Main; no proprietor identity or buildingID assigned. |
| T-021 | E-109; S-121; RL-043 | Fifth Street road-work report only, no storefront/parcel assignment. |

## 1922 Tasks 5–6 identity and visual-verification checkpoint

Current synthesis: [Task 7 model test](../evidence/source-captures/1922-task-7-fire-origin-model-test-2026-08-28.md) refines `E-108` and connects `E-094`–`E-097`, `E-103`, `E-104`, `E-113`, `SM-008`, `B-001`/`B-002`/`B-005`, `P-035`/`P-036`/`P-046` and `BUS-012` **without new identity, ownership or occupancy assignments**. [Task 8 handoff](../evidence/source-captures/1922-task-8-integration-handoff-2026-08-28.md) consolidates eight `1922-F` callouts and remaining online work. Neither model selected; 1922 IN PROGRESS. No IDs renumbered or new IDs needed for the synthesis.

| ID | Connected records | Scope |
| --- | --- | --- |
| E-113 | S-125–S-127; P-046; BUS-012; T-024; OQ-031; RL-040 | Direct Springfield Miller association; candidate comparisons do not establish buyer identities or property boundaries. |
| S-125 / IMG-0409 | E-113; P-046; BUS-012; T-024 | 3 February 1916 Lane County News p1; targeted item and masthead verified. Not 1916 occupancy at 505. |
| S-126 / IMG-0410–IMG-0412 | E-113; P-035/P-036 comparison only | 1920 Portland directory pp542/543/1538; no candidate merger; clipped-edge limits preserved. |
| S-127 / IMG-0413 | E-113; P-036 comparison only | Secondary Medford Gates nomination, only PDF p15 reviewed; no Oregon City buyer bridge. |
| P-046 / T-024 | E-113; S-125; BUS-012 | Gilbert Miller directly named with Springfield firm; retain 1918 C. E. Miller discrepancy. |

## 1916 Courier pages 106–180

| IDs | Connected records | Scope |
| --- | --- | --- |
| S-130; IMG-0479–IMG-0553 | E-116; `newspapers/oregon-city-courier/1916-pages-106-180/` | 75 unchanged original page PDFs, visual ledger and hashes. |
| E-116 | S-130; B-001/B-002/B-003/B-004/B-005 | Coverage and neighboring context, no new target assignment. |
| P-047; P-048; P-049; P-050; P-051 | E-116; S-130 | Hall, Anderson, Martin, Holman, Randall; initials preserved. |
| BUS-033; BUS-034; BUS-035; BUS-036 | E-116; S-130 | Gas branch, chiropractic practice, undertaking establishment, Raasch/Lamb. |
| BUS-007/BUS-026/BUS-027/BUS-028/BUS-029/BUS-031 | E-116; P-001/P-041/P-042/P-044 | Dated neighborhood ad confirmations; no new proprietor or transfer inference. |

## 1915–1916 Polk gazetteer access audit

| IDs | Connected records | Scope |
| --- | --- | --- |
| S-132 / E-118 / RL-044 | B-001; B-002; B-003; B-005; P-001; P-042; P-050; P-051; BUS-007; BUS-027; completed manual callout 1915-D01 | Authenticated visual review of complete Oregon City town section pp. 260–262 and relevant druggist/undertaker classified pages. Trades/names corroborated, but no target Main/Fifth number is printed and no silence is treated as vacancy or absence. |

## 1916 first monthly Courier issues

| IDs | Connected records | Scope |
| --- | --- | --- |
| S-133; IMG-0554–IMG-0611 | E-119; `newspapers/oregon-city-courier/1916-first-monthly-june-december/` | 58 unchanged originals, seven complete monthly issues, hashes/page ledger. |
| E-119 | B-001/B-002/B-005; E-116/E-117 | Target/Fifth context and coverage; no new 503/505 occupant or ledger-to-street-number merger. |
| P-052; BUS-037 | P-053; BUS-038; E-119/S-133 | Schilling move announcement and Pruden advertised succession; transaction details unresolved. |
| BUS-039 | E-119/S-133; E-117 comparison only | Scripture & May 108 Fifth by September 7; no automatic ledger 110 or May & Washburn bridge. |
| BUS-040; BUS-041; BUS-042; BUS-043 | BUS-031; BUS-036; E-119/S-133 | Andresen rearrangement announced June 1; Electric Store completed-move wording July 6. |
| P-054; BUS-044 | E-119/S-133 | Proposed second Hawley unit postponed; not target construction proof. |
| P-050; P-051; BUS-035 | E-116; E-119/S-133 | Joint ad July 6, Holman-alone by August 3; April sale report remains controlling. |

## 1907–1908 uploaded Courier visual review

| Source / media | Evidence | Connected records |
| --- | --- | --- |
| S-135 / IMG-0708 | E-121, E-123 | B-005; T-025; dated 1907 entities below |
| S-136 / IMG-0709 | E-122 | P-056 / BUS-046; T-026; no numbered building assignment |
| S-137 / IMG-0710 | E-121, E-122, E-123 | T-026; intersection-only Surber/Justin; dated 1908 entities below |

| Person | Business | Evidence / source | Building relationship |
| --- | --- | --- | --- |
| P-055 — A. J. Surber | BUS-045 | E-121; S-135, S-137 | B-005, October 1907 only; 1908 number not printed |
| P-056 — Justin & Hitchman | BUS-046 | E-122; S-136, S-137 | No numbered target building assigned |
| P-057 — Strebig | BUS-047 | E-123; S-135 | No numbered target building assigned |
| P-058 — Thomas Hartman | BUS-048 | E-123; S-137 | No numbered target building assigned |
| P-059 — S. Rosenstein | BUS-049 | E-123; S-135 | No numbered target building assigned |
| P-060 — W. Rambo | BUS-050 | E-123; S-135 | No numbered target building assigned |
| P-061 — J. Stewart & Son | BUS-051 | E-123; S-135 | No numbered target building assigned |
| P-062 — John Gohra | BUS-052 | E-123; S-135 | No numbered target building assigned |
| P-063 — D. M. Klemsen | BUS-053 | E-123; S-135 | No numbered target building assigned |
| P-064 — Knapp & Nobel | BUS-054 | E-123; S-137 | No numbered target building assigned |
| P-065 — A. H. Griessen | BUS-055 | E-123; S-135 | No numbered target building assigned |
| P-066 — Carl G. Hodes | BUS-056 | E-123; S-137 | No numbered target building assigned |
| P-067 — Astman & Knightly | BUS-057 | E-123; S-137 | No numbered target building assigned |
| P-068 — L. Buconich | BUS-058 | E-123; S-137 | No numbered target building assigned |
| P-069 — D. McHenry | BUS-059 | E-123; S-137 | No numbered target building assigned |
| P-070 — Bennett & Moore | BUS-060 | E-123; S-137 | No numbered target building assigned |
| P-071 — Gordon E. Hayes | BUS-061 | E-123; S-137 | No numbered target building assigned |
| P-072 — Straight & Salisbury | BUS-062 | E-123; S-137 | No numbered target building assigned |
| P-073 — I. Selling | BUS-064 | E-123; S-135 | No numbered target building assigned |
| P-074 — Albright | BUS-065 | E-123; S-135 | No numbered target building assigned |
| P-096 — Herman Schrader | BUS-063 — Schrader's Bakery | E-123/S-137 business-name anchor; E-093/S-102/S-106 identifies Schrader and the 1912 sale | No numbered target building assigned |

OQ-032/RL-045 track unresolved identities and premises; OQ-026 retains Schrader address limits. [Full review](../evidence/source-captures/1907-1908-surber-justin-main-visual-review.md).

Separate spelling: **P-075 / BUS-066 — Knapp & Noebel**, E-123/S-135,712 Main in 1907; P-064/BUS-054 retains 1908 Knapp & Nobel only. No identity merger.

## 1912 Schrader bakery transfer

| People | Businesses | Evidence / sources | Limits |
| --- | --- | --- | --- |
| `P-096` Herman Schrader; `P-097` Wemmo & Haas | `BUS-063` Schrader's Bakery; `BUS-080` Wemmo & Haas bakeries | `E-093`; `S-102`, `S-106`; compare `E-123`/`S-137` | Main Street bakery among two sold in December 1912; exact number, individual purchaser names, real-estate ownership and later operating span unresolved. |

## 1925 municipal report — context without numbered-building assignment

| Evidence / source | Timeline | Location and limits |
| --- | --- | --- |
| `E-139` / `S-157` | `T-044`: 30 April fire; `T-045`: 18 August flue call | Main between Fifth and Sixth ($15), and unnumbered Fifth Street respectively. No street side, numbered premises, business or proprietor identified. April event appears in `B-005`/501, `B-001`/503 and `B-002`/505 timelines as **context only**; no building relationship is asserted in YAML. Supersedes the conflated April 18 / $2,500 lead. |
| `E-140` / `S-157` | `T-046`: 1925 paving | Fifth from High to Jackson, uphill from Main. Pavement widths do not establish legal street-width change or target-building reconstruction. No numbered-building assignment. |
| `E-141` / `S-157` | No property timeline event assigned | Citywide combined franchise/license revenue and police recordkeeping. Retrieval context only; no named payer, proprietor, premises or target construction event. Full report now 22/22 PDF pages visually reviewed, not annual completion. |

Original report: `records/municipal/annual-reports/1925-municipal-activities-report.pdf`; exact visual coverage and retrieval leads in [review capture](../evidence/source-captures/1925-municipal-report-fire-correction-and-fifth-street-review-2026-09-01.md).

Follow-up finding aid: `S-158`, State Archives Clackamas County inventory, supports retrieval planning for `RL-007`, `RL-010`, `RL-024` and `RL-026`. [Series table and manual callouts](../evidence/source-captures/1925-license-inspection-and-county-records-review-2026-09-01.md). **No `E-###`, `T-###`, entity or historical occupancy/ownership relationship assigned**: original records remain unreviewed and target entries are not yet known to exist.

## 1926 municipal report — no numbered-building assignment

| Source/evidence/media | Connections | Limits |
| --- | --- | --- |
| `S-159` / `E-142` | `T-047` July 10 Sixth/Main false alarm; `T-048` September 20 Sixth/Main damage; `T-049` November 11 Fifth/Main false alarm | No number, side or occupant. `T-049` appears in 501/503/505 timelines as context only; no YAML building relationship. Paramount Restaurant's separate fire has no address and is not assigned to Kwality or 503. |
| `S-159` / `E-143` | `RL-010` license/health-record follow-ups | County-labeled health payment, restaurant-inspection statement and aggregate accounts; no named target occupant or confirmed record custody. |
| `S-159` / `IMG-0726` | PDF 4 embedded downtown aerial | Exposure date and target roof mapping unresolved; no new construction/removal event. |

[Full review and original](../evidence/source-captures/1926-municipal-report-visual-review-2026-09-01.md); 23/23 PDF pages visually verified, **1926 IN PROGRESS**.

## 1919 Gilbert Miller residence / migration corroboration

| Source / evidence | Person | Scope and limit |
| --- | --- | --- |
| `S-160` / `E-144` | `P-046` Gilbert Miller | Visually verified 11 July 1919 family residence at Ninth/Division and move-from-Springfield context. **No direct 505, Wolf & Miller partner, property, or construction relationship assigned.** |

## 1902–1904 legacy branch consolidation

| Source / evidence | Connected records | Scope / limits |
| --- | --- | --- |
| `S-161` / `E-145` | `P-096`; `BUS-063` | Schrader Main-Street Bakery background; no exact later storefront. |
| `S-163` / `E-146` | `BUS-081` | Union Store directly between Fifth/Sixth; later number unresolved. |
| `S-164` / `E-147` | `BUS-082`; `BUS-007` adjacency | Portland Clothing next to Harding; no number. |
| `S-165` / `E-148` | `BUS-083` | Fair Store opposite Post Office; move destination unresolved. |
| `S-166` / `E-149` | `P-001`; `BUS-007` | Harding Drug Store in Willamette Building; later number not backdated. |
| `S-169` | `E-061`; `RL-025` | 24 Aug 1906 Courier OCR corroboration of house-numbering ordinance; not a replacement for canonical plat evidence. |
| `S-170` / `E-150` | `P-050`; candidate `B-005` relationship | Holman move to his Fifth/Main building by 26 Feb 1914; exact 501 mapping unresolved. |

Complete old-branch files, diff and commit log are preserved in `records/repository-history/research-1902-1903-courier-legacy-branch-snapshot.tar.gz`.

## Palace Saloon 1909 person crosswalk

| Person / entity | Related business | Evidence / source | Limits |
| --- | --- | --- | --- |
| `P-098` Ralph O. Smith | `BUS-024` Palace Saloon | `E-152`, `S-172` | 17 Sep. 1909 applicant at Palace Saloon, corner Main/Fifth; 501, grant, title and succession unproved. |

| `P-099` Albert Knapp / A. Knapp | `BUS-024`; `E-154`, `E-155`; `S-174`, `S-175` | 1900 Palace purchaser; 1905 A. Knapp reported seller to A. J. Surber. Same-person identity is a strong inference from same-business chronology, not surname alone. |
| `P-055` A. J. Surber — Palace supplement | `BUS-024`, `BUS-045`; `E-155`, `E-121`; `S-175`, `S-135`, `S-137` | 1905 Palace purchaser; later 1907 exact-501 liquor applicant. The 1905 Palace room is not automatically equated with 501. |

| E-157 | S-177; P-098/P-100; BUS-024 | Ralph O. Smith reported purchase of former partner F. E. Hall's Palace Saloon interest, 25 Jun. 1909. |
| E-158 | S-178; P-098; BUS-024 | Smith Palace Saloon liquor-license application at Fifth/Main, same date. |
| E-159 | S-179; P-037; BUS-024; B-005 | Joseph Wilson Palace Saloon application at Fifth/Main, 20 Jun. 1911; no exact 501 in notice. |
| P-100 F. E. Hall | E-157; S-177; BUS-024 | Former Palace Saloon partner of Ralph O. Smith; full name and legal terms unresolved. |

## 1 September 2026 Fifth Street Restaurant uploaded-page integration

| Record | Connected IDs | Note |
| --- | --- | --- |
| `S-180` / `E-160` | `BUS-070` | 31 Aug. 1916 inspection: Fifth Street Restaurant score 75.3; no proprietor/number. |
| `S-181` / `E-161` / `P-101` | `BUS-070` | W. W. Pollock conducting restaurant in 1919; sanitation fine. |
| `S-182` / `E-162` | `BUS-070` | 26 Aug. 1921 incident-place evidence. |
| `S-183` / `E-163` / `P-102` / `P-103` | `BUS-070`; compare `P-036`, `P-087`, `P-088` | 21 Jul. 1922 L. E. Blakely / C. P. Gates wording; identity conflicts preserved. |

| `S-184` / `E-164` / `P-101` | `BUS-070`; `T-059` | 1 Sep. 1916 direct Pollock / Fifth Street Restaurant / 75.3 inspection listing; exact premises and continuity unresolved. |
| `S-185` / `E-165` / `P-104` | `BUS-070`; `T-060` | 19 Nov. 1920 Guy Proffit reported business interest; legal character/percentage and exact premises unresolved. |
| `S-183` / `E-163` duplicate aliases | `BUS-070` | Two steward filenames uploaded 2 Sep. 2026 are byte-identical to existing 21 Jul. 1922 source; no duplicate PDF or ID created. |

| `S-186` | identity-triage only | 2 Jul. 1914 Courier page; unrelated Miller/Wolfe names, no target partnership evidence. |
| `S-187` / `E-166` | `BUS-012`; `B-002` | 20 Sep. 1918 direct Wolf & Miller advertisement at 505 Main. |
| `S-188` / `E-167` | `BUS-012`; `B-001`, `B-002` | 31 Oct. 1918 answer page prints 503 Main, conflicting with 505 evidence; no move inferred. |

| `S-189` / `E-168` | `BUS-067`; `B-002` | 16 Aug. 1907 Young's Second Hand Store exact 505 Main advertisement; George Young individual identity not explicit. |
| `S-190` / `E-169` | `BUS-024`; `P-037` inference | 14 Mar. 1911 Joseph Wilson Palace Saloon, Fifth/Main license notice; no exact 501 or grant proof. |

## 2 September 2026 Freeze / 514 Main uploaded-page integration
- `S-191` ↔ `E-170` — 20 May 1921 *Oregon City Enterprise* p. 3, W. O. Witham retrospective purchase of A. A. Munden's furniture store at **514 Main**; compared with `S-034` 10 Oct. 1918 **A. A. Mundin, 514 Main**.
- Existing `S-035` ↔ `E-028` expanded with exact preserved Freeze pages for 8 Apr., 20 May, 28 Oct. 1921 and 30 Jun. 1922; no new IDs assigned for repeated ads in the same source/evidence family.

| `S-192` / `E-171` | `BUS-011`; `P-001`; `B-002` | 25 Dec. 1913 Chicago Store fire page; George Harding building-owner wording visually verified; exact 505 mapping remains cross-source inference. |
| `S-193` / `E-172` | `BUS-084`; `B-001` | 18 Oct. 1940 JAGERS exact 503 Main advertisement; J. Jager/New Kwality relationship unresolved. |

## 2 September 2026 — 1907–1910 Fifth/Main supplied-page additions
- `S-194` ↔ `E-173` ↔ `BUS-085` — 1 Mar. 1907 R. A. Sawyer / Charles Albright meat-business succession at Fifth/Main; later `BUS-047` Strebig old-stand clue.
- Existing `S-135` ↔ `E-121` — 4 Oct. 1907 A. J. Surber exact No. 501; supplied PDF derivative reconciled without duplicate ID.
- `S-195` ↔ `E-174` ↔ `BUS-046`, `BUS-045` — 20 Mar. 1908 separate Justin & Hitchman and Surber Fifth/Main applications.
- `S-196` ↔ `E-175` ↔ contextual `BUS-041` — 11 Feb. 1910 Andresen/Stevens 60x210 Main-to-Water property and planned brick-block report; parcel unresolved.
- `S-197` ↔ `E-176` ↔ `BUS-086` — 18 Mar. 1910 M. Justin at Mt. Hood Cafe, Fifth/Main; relationship to `BUS-046` unresolved.
- Timeline IDs: `T-065` through `T-068`. Follow-up: `RL-047`.

| `S-198` / `E-177` | `P-098`; `BUS-024`; `T-069` | 31 Dec. 1909 Ralph O. Smith six-month Palace Saloon application at Main/Fifth; no exact number or grant. |
| `S-199` / `E-178` / `P-105` | `BUS-024`; `E-080`; `T-070` | 17 Jun. 1910 E. R. Case Palace Saloon application prints **510 Main**; preserve address conflict/transition question. |
| `S-032` / `E-026` 14 Apr. 1911 supplement | `BUS-011`; `B-002` | Exact steward page now preserved; Chicago Store directly at 505 Main. |
| `S-035` / `E-028` 13 May 1921 supplement | `P-027`; `BUS-021`; `B-002`; `T-071` | Magnified original prints 505½ Main, as do the May 6, 20 and 27 ads. The May 27 ad adds Opposite Postoffice. |

## 2 September 2026 Palace / pool-hall upload reconciliation
- `S-178` / `E-158` / `P-098` / `BUS-024` — 25 Jun. 1909 Smith Palace Fifth/Main application plus newly preserved 2 Jul. repeat; no second application/grant inferred.
- `S-199` / `E-178` / `P-105` / `BUS-024` — 17 and 24 Jun. 1910 Case Palace notices both print 510 Main; repeated printed number strengthens source wording but does not resolve physical-address conflict.
- `S-172` / `E-152` — newly supplied 17 Sep. 1909 file is an exact duplicate alias of the existing repository PDF; no new ID.
- `S-150` / `E-135` — newly supplied 13 Feb. and 4 Jun. 1920 pool-hall PDFs are exact duplicate aliases of existing repository PDFs; no new IDs.
[Reconciliation record](../evidence/source-captures/1909-1920-palace-poolhall-steward-upload-reconciliation-2026-09-02.md).

## 3 September 2026 — Newton / 427 address test

| Claim | Direct record links | Boundary |
| --- | --- | --- |
| `E-179` / `S-141` / `IMG-0727` / `T-072` | `BUS-087`, `B-016` | June 8 exact 427/phone 517 ad, no proprietor. |
| `E-180` / `S-200`–`S-202` / `IMG-0729`–`IMG-0731` / `T-073` | `P-106`, `BUS-088`; contextual laundry `BUS-068` | Newton directly named; across-the-way report; exact number unresolved. |
| `E-181` / `S-141` / `IMG-0728` / `T-074` | `BUS-089` | Unnumbered Quality Cafe roster; no merger. |
| `E-182` / `S-021` / `SM-008` / `T-075` | `B-016`, `B-005`, `B-009` | 1925 map geometry and use only. |

`OQ-034` / `RL-048`: `P-106` → `B-016` is probable only, not a direct occupancy edge. No `BUS-087`/`BUS-088`/`BUS-089` identity merger and no 503 Kwality linkage. [Full capture](../evidence/source-captures/1922-george-newton-427-main-address-test-2026-09-03.md).

### CCHS P-1469 1890 flood photograph

| Media/source/evidence | Repository record | Boundary |
| --- | --- | --- |
| `IMG-0732` / `S-203` / `E-183` / CCHS `P-1469` | `media/photos/early-main-street/IMG-0732_1890-main-street-flood-cchs-p1469.jpg`; `evidence/source-captures/1890-cchs-p1469-main-street-flood-photo-2026-09-03.md` | CCHS directly supplies 1890 and 6th/Main southwest scene metadata; do not infer an exact 501/503/505 facade or building continuity from the image alone. |

### CCHS P-1456 1890 flood photograph

| Media/source/evidence | Repository record | Boundary |
| --- | --- | --- |
| `IMG-0733` / `S-204` / `E-184` / CCHS `P-1456` | `media/photos/early-main-street/IMG-0733_1890-flood-6th-main-looking-south-cchs-p1456.jpg`; `evidence/source-captures/1890-cchs-p1456-main-street-looking-south-photo-2026-09-03.md` | CCHS directly supplies the 1890, post-recession, Main-looking-south, alley-to-Sixth metadata and duplicate group P-1456/P-1616/P-5519/P-8885. Supplied and committed JPEGs are substantive duplicates, not byte-identical. No exact 501/503/505 facade or building continuity is inferred. |


### CCHS 2008.008.002.309 — 1888 Main Street alley/barber photograph

| Media/source/evidence | Repository record | Boundary |
| --- | --- | --- |
| `IMG-0734` / `S-205` / `E-185` / CCHS `2008.008.002.309` | `media/photos/early-main-street/IMG-0734_1888-main-street-alley-4th-5th-barber-cchs-2008-008-002-309.jpg`; `evidence/source-captures/1888-cchs-2008-008-002-309-main-street-alley-barber-photo-2026-09-03.md` | 1888 Main Street at/near alley between 4th and 5th; visible barber lettering is direct. Exact modern address/side and any 501/503/505 relationship remain unresolved; follow `RL-049` / `OQ-035`. |

### CCHS 2019.001.00179 — Downtown Oregon City historic overview

| Media/source/evidence | Repository record | Boundary |
| --- | --- | --- |
| `IMG-0735` / `S-206` / `E-186` / CCHS `2019.001.00179` | `media/photos/early-main-street/IMG-0735_undated-downtown-oregon-city-4th-6th-overview-cchs-2019-001-00179.jpg`; `evidence/source-captures/undated-cchs-2019-001-00179-downtown-overview-4th-6th-photo-2026-09-03.md` | CCHS identity/title/description direct; steward filename supplies 4th–6th/aerial-view context; exposure date, camera platform/position and exact building/address mapping remain unresolved under `RL-050` / `OQ-036`. |

### CCHS U-1426.005098a — Post Office demolition at Fifth/Main

| Media/source/evidence | Repository record | Boundary |
| --- | --- | --- |
| `IMG-0736` / `S-207` / `E-187` / CCHS `U-1426.005098a` | `media/photos/early-main-street/IMG-0736_undated-post-office-demolition-5th-main-cchs-u1426-005098a.jpg`; `evidence/source-captures/undated-cchs-u1426-005098a-post-office-demolition-5th-main-photo-2026-09-03.md` | Exact supplied/CCHS JPEG. Post Office is southeast Fifth/Main, same east side as 501/503/505 but across Fifth from 501; 1933 is construction year, demolition date unresolved. |

### CCHS P-9379 — Aerial Photograph Oregon City

| Media/source/evidence | Repository record | Boundary |
| --- | --- | --- |
| `IMG-0737` / `S-208` / `E-188` / CCHS `P-9379` / accession `2022.012.001` | `media/photos/aerials/IMG-0737_undated-oregon-city-aerial-cchs-p9379.jpg`; `evidence/source-captures/undated-cchs-p9379-aerial-oregon-city-photo-2026-09-03.md` | CCHS identity/title/description and broad aerial scene are direct. The public record supplies no exposure date; accession `2022.012.001` is not a date. Exact camera details and 501/503/505 building mapping remain unresolved. |

## S-209 / E-189 / IMG-0738 — CCHS MOT:P-502 G. H. Young Store

- Source: `S-209` — CCHS public catalog / steward-supplied photograph, external object `MOT:P-502`.
- Evidence: `E-189` — cataloged **507 Main / 1916** with explicit W. W. Bradley conflict.
- Media: `IMG-0738` — `media/photos/early-main-street/IMG-0738_1916-g-h-young-store-507-main-cchs-p502.jpg`.
- Related entities: `P-076`, `BUS-067`, `B-003`; conflict context `P-041` / `BUS-026`.
- Review: `evidence/source-captures/1916-cchs-p502-gh-young-store-507-main-photo-2026-09-03.md`.

## S-210 / E-190 / IMG-0739 — CCHS MOT:P-370 Young's Curio Store

- Source: `S-210` — CCHS MOT:P-370 and visually verified steward photograph.
- Evidence: `E-190` — visible Young's Curio Store signage, cataloged 507 Main, with 1907/1916 duplicate-date conflict.
- Media: `IMG-0739` — `media/photos/early-main-street/IMG-0739_1907-1916-date-conflict-young-curio-store-507-main-cchs-p370.jpg`.
- Related: `P-076`, `BUS-067`, `B-003`; 1916 conflict context `P-041` / `BUS-026`.
- Research lead: `RL-051` — retrieve and reconcile duplicate MOT:P-6253.
- Review: `evidence/source-captures/1907-1916-cchs-p370-young-curio-store-507-main-date-conflict-2026-09-04.md`.

## S-211 / E-191 / IMG-0740 — CCHS MOT:P-498 Harding Drug Store

- Source: `S-211` — CCHS MOT:P-498 catalog record.
- Evidence: `E-191` — circa-1885 catalog/address and direct full-frame visual content, with retrospective-address caution.
- Media: `IMG-0740` — full Harding storefront frame.
- Related entities: `BUS-007` Harding Drug Store; `P-001` George A. Harding; `B-002` 505 Main; context `BUS-067` / `P-076` George Young.
- Related prior image record: `S-148` / `E-133` / `IMG-0724` (apparent same exposure, 400 × 400 crop, distinct CCHS object and 1880/1880s metadata).
- Review: `evidence/source-captures/circa-1885-cchs-p498-harding-drug-store-505-main-photo-2026-09-04.md`.

## S-212 / E-192 / IMG-0741 — CCHS 2008.008.049.056 Bank of Commerce interior

- Source: `S-212` — exact CCHS catalog-number record for **Interior of the Oregon City Bank of Commerce**.
- Evidence: `E-192` — cataloged **1890 / 512 Main** and direct interior-image content, with attribution limits.
- Media: `IMG-0741` — `media/photos/early-main-street/IMG-0741_1890-oregon-city-bank-of-commerce-interior-512-main-cchs-2008-008-049-056.jpg`.
- Other institutional identifiers: **Lynch-Criteser 056**; **Freytag Collection #1**.
- Limits: **“(1st National)”** and **“Latourette and Myers ?”** remain catalog/uncertain wording; no modern-building, ownership, person-identity, or 503/505 continuity is asserted.
- Review: `evidence/source-captures/1890-cchs-2008-008-049-056-bank-of-commerce-interior-512-main-2026-09-04.md`.

## S-213 / E-193 / IMG-0742 / T-076 — CCHS 1895 lower-Main bluff photograph

- Source: `S-213` — CCHS `2008.008.003.125`.
- Evidence: `E-193` — direct 1895 streetscape; probable/working-hypothesis target-frontage roofline assignment.
- Media: `IMG-0742` — full public CCHS derivative.
- Timeline: `T-076` — 1895 photograph context.
- Related buildings: `B-005` 501, `B-001` 503, `B-002` 505 (later-address mapping only).
- Related map context: `SM-005` / `S-018` / `E-020`.
- Limit: no pre-1906 numbered-address, one-building, occupancy, ownership or continuity inference.
- Review: `evidence/source-captures/1895-cchs-2008-008-003-125-lower-main-third-stairs-target-frontage-2026-09-04.md`.

## S-214 / E-194 / IMG-0743 / T-077 — CCHS 1890–1899 Main Street photograph

- Source: `S-214` — CCHS `2008.008.003.104`.
- Evidence: `E-194` — direct Main Street/date-range streetscape; probable Sixth-to-Fifth viewpoint and later-address mapping.
- Media: `IMG-0743` — full public CCHS derivative.
- Timeline: `T-077` — 1890–1899 photograph context.
- Related buildings: `B-005` 501, `B-001` 503, `B-002` 505 (later-address spatial context only).
- Related fixed-location photo: `S-204` / `E-184` / `IMG-0733`.
- Related map context: `SM-005` / `S-018`; `SM-006` / `S-019`; `E-020`.
- Limit: no pre-1906 numbered-address, exact exposure-year, storefront-boundary, occupancy, ownership or continuity inference.
- Review: `evidence/source-captures/1890-1899-cchs-2008-008-003-104-main-street-sixth-fifth-context-2026-09-04.md`.

## S-215 / E-195 / IMG-0744 / T-078 — CCHS 1895 Welcome Arch at Sixth/Main
- Source: `S-215` — CCHS `2008.008.046.040`, **Oregon City "Welcome Arch"**, 6th and Main, 1895.
- Evidence: `E-195` — fixed Sixth/Main streetscape with steward-identified later 501/503/505 predecessor frontage in right-hand background.
- Media: `IMG-0744` — `media/photos/early-main-street/IMG-0744_1895-oregon-city-welcome-arch-6th-main-cchs-2008-008-046-040.jpg`.
- Timeline: `T-078` — 1895 fixed-location target-block photo context.
- Related buildings: `B-005` / `B-001` / `B-002`; comparisons `S-204` / `E-184`, `S-214` / `E-194`; map `SM-005` / `S-018` / `E-020`.
- Limit: later street numbers are not visible or backdated; exact individual storefront boundaries and structural continuity remain unresolved.
- Review: `evidence/source-captures/1895-cchs-2008-008-046-040-welcome-arch-6th-main-target-frontage-2026-09-04.md`.

- Signage re-review: `IMG-0744` directly shows **E. E. WILLIAMS. / GROCERIES / FRUIT-FEED** and a separate sign containing **FASHION**; later 501/503/505 storefront assignment remains unresolved. The `(1)` steward re-upload is an exact byte duplicate and does not create a new ID.
## S-216 / E-196 / IMG-0745 / T-079 — CCHS 1960 Promenade at Fifth Street downtown view
- Source: `S-216` — CCHS `2008.008.003.257`, **Oregon City (view from the Promenade at 5th St.)**, 1960.
- Evidence: `E-196` — dated elevated downtown context; exact 501/503/505 building assignment unresolved.
- Media: `IMG-0745` — `media/photos/early-main-street/IMG-0745_1960-oregon-city-promenade-5th-street-cchs-2008-008-003-257.jpg`.
- Timeline: `T-079` — 1960 downtown view.
- Review: `evidence/source-captures/1960-cchs-2008-008-003-257-promenade-5th-view-2026-09-04.md`.

## S-217 / E-197 / IMG-0746 / T-080 — CCHS P-1317 Fifth Street bluff view
- Source: `S-217` — CCHS `P-1317`, **Oregon City - View from Bluff**, description fixes Bluff at Fifth Street.
- Evidence: `E-197` — project-steward probable identification of the branch-obscured predecessor 501/503/505 frontage; individual later-address mapping and exposure date unresolved.
- Media: `IMG-0746` — `media/photos/early-main-street/IMG-0746_undated-oregon-city-view-from-bluff-5th-street-cchs-p1317.jpg`.
- Timeline: `T-080` — undated bluff-view context.
- Review: `evidence/source-captures/undated-cchs-p1317-oregon-city-view-from-bluff-5th-street-target-frontage-2026-09-04.md`.

## CCHS P-6974 — 1908 510–512 7th Street photograph

- Source/evidence/media: `S-219` / `E-199` / `IMG-0748`.
- Businesses: `BUS-090` Friedrich's Hardware; `BUS-091` Little's Confectionery.
- Cataloged people: `P-392` Richard Friedrichs; `P-393` Walter Little (1908 confectionery identification).
- Identity guardrail: `P-393` is **not merged** with `P-090` Walter L. Little; same-person question remains unresolved.
- Catalog identifiers: `P-6974`; `2008.008.001.320`; Society 320; Society Photo #320; Ferguson Collection #18.
- Review: `evidence/source-captures/1908-cchs-p6974-friedrich-little-510-512-7th-2026-09-04.md`.

| `IMG-0749` CCHS `P-4565` | `S-220`, `E-200`, `T-081`, `BUS-004`, `BUS-005`, `BUS-007`, `BUS-023`, `BUS-092`, `BUS-093`, `BUS-094`, `B-001`, `B-002`, `B-003` | Circa-mid-1960s pre-fire Main Street business lineup; directly shows TAVERN/505 and multiple neighboring signs; visible 5th/Main blades conflict with catalog Main/McLoughlin wording. |

| `IMG-0750` CCHS `P-1293` | `S-229`, `E-203`, `T-082`, `B-001`, `B-002`, `B-005`, `E-011`, `E-021`, `E-101`, `E-102` | CCHS-cataloged 1975 aerial; 505 visibly deeper rearward than 503; 501 absent; supplied title says 1981, catalog metadata says 1975. |

| `IMG-0751` CCHS `P-4564` | `S-230`, `E-204`, `T-083`, `BUS-095`, `BUS-096`, `BUS-004`, `B-001` | Circa-mid-1960s Mobil/Hagen opposite-corner scene. Mobil and Hagen signage direct; project steward places camera at/near The Wheel/503 looking southeast. `BUS-004` / `B-001` are camera-position context only; 503/505 facades are not depicted. |

| `IMG-0752` CCHS `P-4563` | `S-231`, `E-205`, `T-084`, `BUS-097`, `BUS-098` | Circa-mid-1960s northeast 5th/Main neighboring-corner scene; American Cleaners and Outdoor Store documented; target 503/505 facades not shown. |

| `IMG-0753` CCHS `P-1311` | `S-232`, `E-206`, `T-085`, `BUS-004`, `B-001`, `BUS-005`, `B-002` | 1955–1965 bluff-at-4th view; enlarged review supports The Wheel on 503 and 505 Tavern signage on adjacent 505; exact exposure year unresolved. |

| `IMG-0754` / `S-233` / `E-207` / CCHS `P-4562` | `media/photos/main-street/IMG-0754_circa-mid-1960s-us-post-office-rear-5th-main-cchs-p4562.jpg`; `evidence/source-captures/cchs-p4562-mid-1960s-post-office-rear-5th-main-2026-09-05.md` | Supplied CCHS metadata identifies intact U.S. Post Office rear view at Fifth/Main, related `U-1426.005109d`; cross-check `E-102` and demolition image `S-207` / `E-187` / `IMG-0736`. “Circa mid-1960s?” remains tentative. |

## S-234 / E-208 / IMG-0755 — CCHS 2008.008.049.057 Bank of Commerce exterior

| Record | Links | Notes |
| --- | --- | --- |
| `S-234` / `E-208` / `IMG-0755` | `S-212` / `E-192` / `IMG-0741` related interior | 1891 exterior: **COMMERCIAL BANK** directly visible; CCHS catalogs 512 Main. Later demolition/renumbering, stone-remnant, and moved-rooming-house history retained as attributed catalog annotation. |

| `IMG-0756` / `S-235` / `E-209` / CCHS `2008.008.002.425` | `media/photos/aerials/IMG-0756_1947-oregon-city-aerial-cchs-2008-008-002-425.jpg`; `evidence/source-captures/cchs-2008-008-002-425-1947-oregon-city-aerial-2026-09-05.md` | CCHS catalogs the high-oblique Oregon City aerial as **1947**; independent chronological control between `IMG-0009` and `IMG-0010`. Exact 501/503/505 roof mapping remains unresolved pending fixed-landmark alignment. |

## S-236 / E-210 / IMG-0757 / T-087 — CCHS P-1128, 1936 Fifth/Main bluff view

| Record | Links | Notes |
| --- | --- | --- |
| `S-236` / `E-210` / `IMG-0757` / `T-087` | `B-002`; `BUS-013`; `S-036` / `E-033` | Exact 1936 CCHS photograph. Steward maps target storefront to 505; probable **FARR'S** sign and likely pool wording combine with independent City business/address evidence to strongly support Farr's Pool Hall at 505 in 1936. Exact full sign text/opening date remain unresolved. |

## S-237 / E-211 / IMG-0758 / T-088 — CCHS P-1043, 1930s Sixth-to-Fifth Main Street view

| Record | Links | Notes |
| --- | --- | --- |
| `S-237` / `E-211` / `IMG-0758` / `T-088` | `B-001`, `B-002`, `B-003`; cross-check `S-236` / `E-210` / `IMG-0757` | 1930–1939 streetscape from Sixth toward Fifth; direct business-sign roster. 503/505 exact signage unresolved in this frame; use as spatial/address-sequence control. |

| `IMG-0759` / `S-238` / `E-212` / CCHS `P-1032` | `media/photos/main-street/IMG-0759_1936-1939-oregon-city-from-bluff-highway99e-cchs-p1032.jpg`; `evidence/source-captures/cchs-p1032-1936-1939-oregon-city-from-bluff-highway99e-2026-09-05.md` | CCHS 1936–1939 bluff view. Direct broad transportation/commercial context; 503/505 sign text remains unresolved at current image scale and is not treated as negative occupancy evidence. |

| `IMG-0760` / `IMG-0772` / `S-239` / `E-213` / CCHS `P-9594` | `media/photos/main-street/IMG-0760_1922-11-arch-temporary-bridge-fifth-main-cchs-p9594.jpg`; steward crop `media/photos/main-street/IMG-0772_1922-p9594-501-503-505-zoom-steward-screenshot.jpg`; `evidence/source-captures/cchs-p9594-nov-1922-arch-temporary-bridge-fifth-main-2026-09-05.md`; `evidence/source-captures/2026-09-13-cchs-p9594-1922-503-505-zoom-rereview.md` | November 1922 view. Steward identifies 501 at left, an apparent intervening 503 position, and shadowed substantial 505 mass. Working structural interpretation only; not proof of 503 vacancy, 505 continuity, construction date, or July fire address. |

| `S-240` / `E-214` / `BUS-099` | `S-237` / `E-211` / `IMG-0758` | 1 Mar. 1943 *Amplifier* official page text gives Fain's Men's Store at **511 Main**; scan not visually opened, so OCR/TEXT ONLY. Combined with direct P-1043 sign, 1930s Fain's=511 is probable pending contemporary exact-address confirmation. <!-- P-1043 / Fain's 511 Main address follow-up — 2026-09-05 --> |

| `IMG-0761` CCHS `P-5577` | `S-241`, `E-215`, `T-089`; `B-001`, `B-002`, `B-005` context | 1922 aerial of Willamette Falls/West Linn/Oregon City. Fifth/Main target district is in frame, but exact 501/503/505 detail and pre/post-July-fire state are unresolved because the catalog gives no month. Companion sequence: P-4776/P-5578/P-5579/P-5580. |

| `IMG-0762` / `S-242` / `E-216` / `T-090` / CCHS `P-5578` | `B-005`; cross-check `S-241` / `E-215` / `IMG-0761` and `E-097` | CCHS title says 1922 but Date made says 1927. At the steward-mapped historic 501 position, the visible mass appears two stories tall; exact 501 number and Gates identity remain unresolved. |

| `IMG-0763` / `S-243` / `E-217` / CCHS `P-1241` | `B-005`, `B-001`, `B-002`; `T-091` | Circa-1900 bluff view titled Main between Fifth and Seventh; steward maps far-left frontage to later 501-505 area. Exact numbered boundaries/building continuity unresolved. |

| `IMG-0764` / `S-244` / `E-218` / CCHS `P-1798` | `media/photos/early-main-street/IMG-0764_1902-09-01-labor-day-parade-5th-main-cchs-p1798.jpg`; `evidence/source-captures/cchs-p1798-1902-09-01-labor-day-parade-5th-main-signs-2026-09-05.md` | 1 Sep. 1902 Fifth/Main Labor Day parade. Readable Ringling Bros./General Arthur advertising; low-profile target-area form is a probable one-story/tall-false-front predecessor state. Faded occupant lettering and later 501/503/505 mapping unresolved. |

| `2008.008.005.002` CCHS 1896 Sixth/Main | `S-245` | `IMG-0765` / `media/photos/early-main-street/IMG-0765_1896-6th-main-predecessor-501-505-cchs-2008-008-005-002.jpg` | `E-219`, `T-092` | `B-005`, `B-001`, `B-002`, `BUS-007` |

| `IMG-0766` / `S-246` / `E-220` / CCHS `2008.008.005.003` | `media/photos/early-main-street/IMG-0766_1896-5th-main-looking-ne-cchs-2008-008-005-003.jpg`; `evidence/source-captures/cchs-2008-008-005-003-1896-5th-main-looking-ne-signs-addresses-2026-09-05.md` | 1896 Fifth/Main view; visible Albright cold-storage, Wilhelm Tell House and Schlitz signs. Albright strongly correlates to later Fifth/Main old-stand evidence; exact later 501/503/505 numbers unresolved. |

## S-247 / E-221 / T-093 — January 1917 427 Main corner control
<!-- 1917 January unsampled Courier visual review — 2026-09-05 -->

| Record | Links | Notes |
| --- | --- | --- |
| `S-247` / `E-221` / `T-093` | `B-016`; `BUS-100`, `BUS-101`; identity leads `BUS-032`, `BUS-047`; later `BUS-087` | 25 Jan. 1917 p6 directly gives W. B. Eddy's Store at **427 Main Street, Corner 5th** and names Strebig Meat Market as former building occupant. No cross-period business merger or physical-building continuity is assumed. |
| `BUS-100` | `S-247`, `E-221`, `B-016`, `T-093` | W. B. Eddy's Store at 427 on 25 Jan. 1917; prior room not numbered. |
| `BUS-101` | `S-247`, `E-221`, `B-016`, `T-093` | Strebig Meat Market named only as former 427 building occupant; exact occupancy dates/proprietor unresolved. |

## S-248 / E-222 — February 1917 visual-review continuation
<!-- 1917 February unsampled Courier visual review — 2026-09-05 -->

| Record | Links | Notes |
| --- | --- | --- |
| `S-248` / `E-222` | 1917 annual audit; `S-134` / `E-120`; `S-247` / `E-221` | 8/15/22 Feb. complete-page batch, **28/28 pages visually reviewed**. Selected direct anchors repeat 619 Main, 108 Fifth and 612 Main. No exact 501/503/505/507/509/511 occupant established; no continuity or vacancy inference. |

## S-249 / E-223 — Raye Weaver identity anchor

| Record | Links | Notes |
| --- | --- | --- |
| `S-249` / `E-223` | `P-006` | Visually verified City cemetery row records Raye W. Grisham's maiden name as Weaver; age 94 conflicts with obituary age 93. |
| `S-250` / `E-224` | `P-006`, `P-008`, `P-022` | Oregonian obituary directly names Sheila Wiitanen as Raye's daughter and Floyd La Farlette / Cliff Grisham as deceased husbands; no 503/505 business claim. |
| `S-251` / `E-225` | `B-001`, `BUS-004`, compare `E-049` | Official OLCC indexed text names Maurice Enterprises Inc at The Wheel Bar & Grill, 503 Main, license 104145 expiring 3/31/09; OCR/TEXT ONLY pending visual page verification. |

## S-252 / E-226 — 8 March 1917 visual-review checkpoint
<!-- 1917 March 8 Courier visual review — 2026-09-05 -->

| Record | Links | Notes |
| --- | --- | --- |
| `S-252` / `E-226` | 1917 annual audit; `S-134` / `E-120`; `S-247` / `E-221`; `S-248` / `E-222` | 8 Mar. complete issue, **10/10 pages visually reviewed**. Direct controls repeat 619 Main, 612 Main and Fifth/Main. No exact 501/503/505/507/509/511 or new 427 Main occupant established; no continuity or vacancy inference. |

## S-253 / E-227 — remaining March 1917 visual review and Jones Drug 617 refinement
<!-- 1917 March 15-29 Courier visual review — 2026-09-05 -->

| Record | Links | Notes |
| --- | --- | --- |
| `S-253` / `E-227` | `BUS-040`; `B-013`; `T-032`; 1917 annual audit | 15/22/29 March batch, **28/28 pages visually reviewed**. Jones Drug directly at **617 Main** on 15 and 22 March; 29 March says Main Street only. No exact 501/503/505/507/509/511 or new 427 occupant; no continuity/vacancy inference. |

## S-254 / E-228 — 503 downstream ownership follow-up

| Record | Links | Notes |
| --- | --- | --- |
| `S-254` / `E-228` | `B-001` | Public-record-derived 2 Dec. 2002 / $200,000 503 transaction; parties hidden. |
| `S-255` / `E-229` | `B-001`, `B-002`, `P-394`, `P-007`, `P-008` | 2010 assessment-derived page names Maurice Shahtout at 503 and Richard M. & Sheila J. Wiitanen at 505; original County roll/deeds pending. |
| `S-256` / `E-230` | `B-001`, `BUS-004` | Official County BPP account P2252284 names Maurice Enterprises Inc (The Wheel Bar & Grill); row has no address. |
| `P-394` Maurice Shahtout | `B-001`, `BUS-004`, `E-229`, `S-255` | Named on the 2010 503 land/building assessment-derived entry; exact deed and Maurice Enterprises relationship unresolved. |

## S-257 / E-231 — remaining April 1917 Courier visual review
<!-- 1917 April 12-26 Courier visual review — 2026-09-05 -->

| Record | Links | Notes |
| --- | --- | --- |
| `S-257` / `E-231` | 1917 annual audit; `S-134` / `E-120` | 12/19/26 April batch, **24/24 pages visually reviewed**. April totals 4 issues / 32 pages with the April 5 sample. Repeated 612 Main, 619 Main and Fifth/Main controls; no exact 501/503/505/507/509/511 or new 427 occupant; no continuity/vacancy inference. |

## S-258 / E-232 — remaining May 1917 Courier visual review
<!-- 1917 May 10-31 Courier visual review — 2026-09-05 -->

| Record | Links | Notes |
| --- | --- | --- |
| `S-258` / `E-232` | 1917 annual audit; `S-134` / `E-120` | 10/17/24/31 May batch, **32/32 pages visually reviewed**. May totals 5 issues / 40 pages with the May 3 sample. Repeated 612 Main, 619 Main and Fifth/Main controls; no exact 501/503/505/507/509/511 or new 427 occupant; no continuity/vacancy inference. |

## S-259 / E-233 — remaining June 1917 Courier visual review
<!-- 1917 June 14-28 Courier visual review — 2026-09-05 -->

| Record | Links | Notes |
| --- | --- | --- |
| `S-259` / `E-233` | 1917 annual audit; `S-134` / `E-120` | 14/21/28 June batch, **24/24 pages visually reviewed**. June totals 4 issues / 32 pages with the June 7 sample. Repeated 612 Main, 619 Main and Fifth/Main controls; no exact 501/503/505/507/509/511 or new 427 occupant; no continuity/vacancy inference. |

## S-260 / E-234 — remaining July 1917 Courier visual review
<!-- 1917 July 12-26 Courier visual review — 2026-09-05 -->

| Record | Links | Notes |
| --- | --- | --- |
| `S-260` / `E-234` | 1917 annual audit; `S-134` / `E-120` | 12/19/26 July batch, **24/24 pages visually reviewed**. July totals 4 issues / 32 pages with the July 5 sample. Repeated 612 Main and 619 Main controls; no exact 501/503/505/507/509/511 or new 427 occupant. July 12 p.8 target-number text hits are draft serials, not addresses. |

## S-261 / E-235 — remaining August 1917 Courier visual review
<!-- 1917 August 09-30 Courier visual review — 2026-09-05 -->

| Record | Links | Notes |
| --- | --- | --- |
| `S-261` / `E-235` | 1917 annual audit; `S-134` / `E-120` | 9/16/23/30 August batch, **26/26 pages visually reviewed**. August totals 5 issues / 32 pages with the August 2 sample. Repeated 612/619 Main controls; 23 August adds 718 Main. No exact 501/503/505/507/509/511 or new 427 occupant. August 9 p.1 507/509 hits are draft identifiers, not addresses. |

## S-262 / E-236 — remaining September 1917 Courier visual review
<!-- 1917 September 13-27 Courier visual review — 2026-09-05 -->

| Record | Links | Notes |
| --- | --- | --- |
| `S-262` / `E-236` | 1917 annual audit; `S-134` / `E-120` | 13/20/27 September batch, **24/24 pages visually reviewed**. September totals 4 issues / 32 pages with the September 6 sample. Sep. 27 directly confirms Theroux at 519 Main and Jones Drug at 617 Main; recurring 612/619 controls. No exact 501/503/505/507/509/511 or new 427 occupant; 20 Sep. apparent 505 is a bank total, not an address. |

## S-263 / E-237 — remaining October 1917 Courier visual review
<!-- 1917 October 11-25 Courier visual review — 2026-09-05 -->

| Record | Links | Notes |
| --- | --- | --- |
| `S-263` / `E-237` | 1917 annual audit; `S-134` / `E-120` | 11/18/25 October batch, **24/24 pages visually reviewed**. October totals 4 issues / 32 pages with the October 4 sample. Jones Drug is directly at 617 Main on Oct. 11 and 18; recurring 612/619 controls. The Oct. 25 Jones ad has no exact street number. No exact 501/503/505/507/509/511 or new 427 occupant. |

## S-264 / E-238 — remaining November 1917 Courier visual review
<!-- 1917 November 08-29 Courier visual review — 2026-09-05 -->

| Record | Links | Notes |
| --- | --- | --- |
| `S-264` / `E-238` | 1917 annual audit; `S-134` / `E-120` | 8/15/22/29 November batch, **32/32 pages visually reviewed**. November totals 5 issues / 40 pages with the Nov. 1 sample. Recurring 612/619 controls; unsampled Jones ads lack exact numbers. Adams building-removal wording is direct by Nov. 15 but unnumbered. No exact 501/503/505/507/509/511 or new 427 occupant. |

## S-265 / E-239 — December 1917 Courier year end
<!-- 1917 December Courier year-end continuation — 2026-09-05 -->

| Record | Links | Notes |
| --- | --- | --- |
| `S-265` / `E-239` | 1917 annual audit; `S-134` / `E-120` | Dec. 20/27 8/8 each; Dec. 13 23 genuine pages + true-page-21 gap. Annual Courier: 52 issue dates, 51 complete + one partial, 435 genuine pages. No exact target occupant. |

## LaFarlette Coquille primary-source preservation — 6 September 2026
<!-- LaFarlette Coquille primary-source preservation — 2026-09-06 / crosswalk -->

- `S-268` / `E-242` → `P-022` — `newspapers/coquille-valley-sentinel/lafarlette-primary-sources/1947-08-07-p13-anderson-lafarlette-mail-contract.pdf`
- `S-269` / `E-243` → `P-022` — `newspapers/coquille-valley-sentinel/lafarlette-primary-sources/1951-10-18-p4-myrtle-lodge-new-owners.pdf`
- `S-270` / `E-244` → `P-006`, `P-022` — `newspapers/coquille-valley-sentinel/lafarlette-primary-sources/1953-06-11-p3-myrtle-lodge-banquet.pdf`
- `S-271` / `E-245` → `P-006`, `P-022` — `newspapers/coquille-valley-sentinel/lafarlette-primary-sources/1954-03-11-p1-raye-lafarlette-profile.pdf`

<!-- 708-monroe-canonical-sync-2026-09-06 -->
## 6 September 2026 — 708 Monroe / Clarence P. Farr separation control

| Record | Links | Handling rule |
| --- | --- | --- |
| `S-273` / `E-247` | `B-017`, `P-395` | February 1946 municipal recreation rent: **708 Monroe**, not 505 Main; OCR/TEXT ONLY pending scan certification. |
| `S-274` / `S-275` / `E-248` | `P-395` | `C. P. Farr → Clarence P. Farr` is **STRONG CROSS-SOURCE INFERENCE**; do not merge with `P-028` Edwin F. Farr. |
| `S-276` / `E-249` | `B-017` | Modern 919 7th / 709 Monroe same-APN control strongly separates the 708 premises; historic 708 title remains unresolved. |

## Myrtle Lodge / Coaledo location batch — 6 September 2026
<!-- Myrtle Lodge Coaledo location and Town Club lead — 2026-09-06 / crosswalk -->

- `S-277` / `E-250` / `BUS-102` → `P-006`, `P-022` — primary Coaledo location/name batch and Myrtle Lodge business record.
- Existing `S-269` / `E-243` → `BUS-102`, `P-022` — 18 Oct. 1951 Elkins/Floyd new-ownership advertisement.
- Existing `S-270` / `E-244` → `BUS-102`, `P-006`, `P-022` — 11 Jun. 1953 Raye/Floyd hosting/involvement record; no independent Raye legal-ownership upgrade.
- South Powers Town Club House remains an unassigned business/entity lead pending identification and a LaFarlette bridge.

## Town Club licensing-route control — 6 September 2026
<!-- LaFarlette Town Club licensing route — 2026-09-06 / crosswalk -->

- `S-278` / `E-251` → `P-006`, `P-022`, `MF-050` — 1954–55 Coos County/OLCC renewal-route controls; no Town Club license identity established.
- `MF-050` → `registers/research-requests/coos-town-club-lafarlette-1953-1957-liquor-business-record-request-2026-09-06.md` — Coos County Clerk + Oregon State Archives targeted 1953–57 licensing/ownership requests.
- Candidate remains separate: `S-277` / `E-250` documents the 1940s South Powers Town Club House but does not bridge it to the LaFarlettes.

## P-396 / BUS-103 — W. S. Eddy / Fashion Stable
<!-- 1917 Enterprise April visual review and page-8 gap — 2026-09-06 -->

| Person | Business | Evidence / source | Building relationship |
| --- | --- | --- | --- |
| `P-396` W. S. Eddy | `BUS-103` Fashion Stable | 1915 `E-112`/`S-124`, `E-114`/`S-128`; April 1917 `E-252`/`S-279` | No numbered building assigned. 1915 relative location Fifth between Main/Water; April 1917 Main between Fourth/Fifth. No 110 Fifth or 427 Main bridge. |

## S-280 / E-253 — May 1917 Enterprise closeout
<!-- 1917 Enterprise May visual closeout — 2026-09-06 -->

- `B-018` — 106 Fifth exact-address National Guard enlistment use, 25 May 1917.
- `P-396` / `BUS-103` — W. S. Eddy / Fashion Stable Main-between-Fourth/Fifth observation extended through 25 May.
- `BUS-104` — Farr Brothers Store / Meat Market; 25 May 1917 direct meat-market wording, later official 919 7th / Clarence Farr context; separate from `BUS-013` 505 Main.
- `T-094` — dated 106 Fifth timeline event.

## S-281 / E-254 — June 1917 Enterprise continuation
<!-- 1917 Enterprise June visual closeout — 2026-09-06 -->

| Source / evidence | Related entities | Relationship |
| --- | --- | --- |
| `S-281` / `E-254` | `P-396`, `BUS-103` | Five June p7 ads continue W. S. Eddy / Fashion Stable at Main between Fourth and Fifth through 29 June; no number. |
| `S-281` / `E-254` | `BUS-104` | 22 June p6 County Court expenditures include Farr Bros.; no address/proprietor/new trade description. |

## S-282 / E-255 — 1958 Wheel exact-address transition control
<!-- Flor Kwality Wheel 1957-1958 transition sync — 2026-09-06 -->

| Record | Links | Handling rule |
| --- | --- | --- |
| `S-282` / `E-255` | `B-001`, `BUS-004`; compare `P-025` / `E-032` | 22 Aug. 1958 visually verified ad directly gives **Wheel Cafe & Lounge, 503 Main, 9106**. Pair with 1957 Flor only to bracket an unresolved transition; do not promote Flor to Wheel owner/operator without a bridge. |

## T-095 / RL-052 — 1917 pool-room regulatory amendment
<!-- 1917 Enterprise June pool-room regulatory amendment — 2026-09-06 -->

| Records | Connection | Limit |
| --- | --- | --- |
| `S-281` / `E-254` | 8 Jun. 1917 Enterprise p3 citywide pool-room/cigar-license discussion | Direct published regulatory wording; no particular room/address/operator |
| `T-095` | Dated citywide regulatory chronology | Not a 503/505 occupancy event |
| `RL-052` | Underlying 1911 ordinance + 1917 amendment/outcome recovery | Online-first; ordinance lineage still unresolved |
| `BUS-019` / `B-001` | Context for 1912 Smith “Pool Room, Cigars and Tobacco” at 503 | Does not prove compliance, violation or separate cigar-license status |

## S-283 / E-256 — 16 May 1958 Wheel exact-address control
<!-- Wheel Cafe May 1958 earliest recovered anchor — 2026-09-07 -->

| Record | Links | Handling rule |
| --- | --- | --- |
| `S-283` / `E-256` | `B-001`, `BUS-004`; compare `P-025` / `E-032` and later `S-282` / `E-255` | Visually verified 16 May 1958 ad directly gives **Wheel Cafe & Lounge, 503 Main, 9106**. Earliest currently recovered exact-address ad; not an opening, proprietor, license, rename, or sale record. |

<!-- 505-shpo-30539-visual-review-2026-09-07 -->
## S-284 / E-257 / E-258 — Oregon SHPO 30539, 505 Main May 2000 individual survey
- `S-284` → visually verified 3-page official SHPO survey scan for `B-002`.
- `E-257` → `B-002` / `BUS-014` Harr's Recreation Center / `BUS-015` Well's Recreation; exact survey wording verified, underlying 1945/1953 directory pages unresolved.
- `E-258` → `B-002` / `P-007` Richard / Dick Wiitanen / `P-008` Sheila Wiitanen; official May 2000 owner-field snapshot, not deed proof.

## S-285 / E-259 — 28 March 1958 Wheel exact-address control
<!-- Wheel Cafe March 1958 earliest recovered anchor — 2026-09-07 -->

| Record | Links | Handling rule |
| --- | --- | --- |
| `S-285` / `E-259` | `B-001`, `BUS-004`; compare `P-025` / `E-032`, later `S-283` / `E-256` and `S-282` / `E-255` | Visually verified 28 Mar. 1958 ad directly gives **Wheel Cafe & Lounge, 503 Main, 9106**. Earliest currently recovered exact-address ad; not an opening, proprietor, license, rename, sale, or transfer date. |

## S-286 / E-260 — July 1917 Enterprise visual closeout
<!-- 1917 Enterprise July visual closeout — 2026-09-07 -->

- `S-286` → preserved 6/13/20/27 July Enterprise scans and `evidence/source-captures/1917-enterprise-july-06-27-visual-review-2026-09-07.md`.
- `E-260` → `P-396` / `BUS-103` Fashion Stable continuation through 27 July; `BUS-104` Farr Brothers 20 July market-report/expenditure observations.
- No `B-001` / `B-002` occupant relationship is created: the target-address result is bounded coverage only.

## S-287 / E-261 — August 1917 Enterprise complete visual batch
<!-- 1917 Enterprise August visual closeout — 2026-09-07 -->

- `S-287` / `E-261` → `P-396` / `BUS-103`: Fashion Stable Main-between-Fourth/Fifth observation extended through **31 Aug 1917**.
- `S-287` / `E-261` → `BUS-104`: Farr Bros. market-report credits on 3/10/17/24 Aug; 31 Aug provider-line change does not establish closure/sale/relocation.
- `S-287` / `E-261` → address register: 3 Aug p5 directly prints Mrs. J. C. Napier at **512½ Main**, corroborating reinspection of the already registered 2 Aug Courier source and correcting its older summary transcription.
- No target building, tenancy, ownership or 505 Farr/Harr bridge is created by this batch.

## S-288 / E-262 — September 1917 Enterprise complete visual batch
<!-- 1917 Enterprise September visual closeout — 2026-09-07 -->

- `S-288` / `E-262` → `P-396` / `BUS-103`: Fashion Stable Main-between-Fourth/Fifth observation extended through **28 Sep 1917**.
- `S-288` / `E-262` → `BUS-104`: Farr Brothers direct 14/28 Sep market-report credits and 14 Sep county-expenditure appearance; no address/proprietor/505 merge.
- `S-288` / `E-262` → `BUS-105`: J. C. Penney Co. / The Golden Rule, **Main Street between Fifth and Sixth, phone 270**, 14 Sep 1917; no numbered-building assignment.
- No target building/tenancy/ownership event is created from the September no-hit.

## S-289 / E-263 — January 1919 complete monthly local-newspaper visual batch
<!-- 1919 January Enterprise Courier visual review — 2026-09-07 -->

- `S-289` / `E-263` → `BUS-106` / `P-397`: Ohio Painless Dentists / Ohio Dentists, 507½ Main; J. G. Nash manager on 10/17/31 Jan.; direct `over Harding's Drug Store` wording.
- `S-289` / `E-263` → `BUS-007` / `B-003`: pushes the 507½-over-Harding spatial configuration back to 2 Jan. 1919; lower `507 Main` for Harding remains **STRONG INFERENCE**, not direct.
- `S-289` / `E-263` → `BUS-073`: Pantorium Cleaners directly at **500 Main** on 2 Jan. 1919.
- No 501/503/505 building event is created from the January no-hit.

## S-290 / E-264 — February 1919 complete monthly local-newspaper visual batch
<!-- 1919 February Enterprise Courier visual review — 2026-09-07 -->

- `S-290` / `E-264` → Cox pool-hall research: yearly license, sale to Mr. Rohrberg, intended 12 Feb. handover; address unresolved.
- `S-290` / `E-264` → `BUS-106` / `P-397`: Ohio Dentists / J. G. Nash continue at **507½ Main over Harding's Drug Store** through 28 Feb.
- `S-290` / `E-264` → `BUS-029` / `P-044`: Theroux Music House directly at **210 Seventh** on 7/14/21 Feb.
- `S-290` / `E-264` → `BUS-104`: Farr Brothers market-report credits 21/28 Feb.; no Farr's Pool Hall merge.
- No 501/503/505 building event created from the February no-hit.

## S-291 / E-265 / T-098 — March 1919 complete monthly local-newspaper visual batch
<!-- 1919 March Enterprise Courier visual review — 2026-09-07 -->

- `S-291` / `E-265` / `T-098` → Cox billiard research: **F. D. Cox license transferred to F. D. Rohberger**, called new owner of the parlors; premises number unresolved; February `Mr. Rohrberg` form remains a name conflict.
- `S-291` / `E-265` → `BUS-106` / `P-397` / `B-003`: Ohio Dentists / J. G. Nash continue at **507½ Main over Harding's Drug Store** through 21 Mar.; Harding lower exact number remains inference.
- `S-291` / `E-265` → `BUS-104`: Farr Brothers market-report credits on 7/21/28 Mar., no address/proprietor and no Farr-pool-hall merge.
- `S-291` / `E-265` → `BUS-029` / `P-044`: Theroux Music House directly at **210 Seventh Street** on 28 Mar.
- No 501/503/505 building event is created from the March no-hit.

## S-292 / E-266 — April 1919 complete monthly local-newspaper visual batch
<!-- 1919 April Enterprise Courier visual review — 2026-09-07 -->

- `S-292` / `E-266` → 15 Apr. Post Office move to Fifth/Main; two combined rooms owned as First National Bank + Barlow-David heirs; strong cross-source relation to `E-094` Block 26 Lots 6 + 5; exact numbered bay unresolved.
- `S-292` / `E-266` → unresolved 1918 Latourette vs. 1919 bank/Barlow-David Post Office ownership-description conflict.
- `S-292` / `E-266` → `BUS-106` / `P-397` and Harding spatial context: 507½ Main over Harding's Drug Store on 11 Apr.
- `S-292` / `E-266` → `BUS-104` Farr Brothers market-report continuation and `BUS-029` / `P-044` Theroux at 210 Seventh.
- `T-099` → 15 Apr. 1919 Post Office move event.

## S-293 / E-267 — May 1919 complete monthly local-newspaper visual batch
<!-- 1919 May Enterprise Courier visual review — 2026-09-07 -->

- `S-293` / `E-267` → **Sandy Department** `Wolf building` alteration/new-confectionery item on 16 May; visually ruled out as an Oregon City/503/505 lead, with no entity/address bridge created.
- `S-293` / `E-267` → `BUS-106` / `P-397` and `B-003` context: Ohio Dentists at 507½ Main over Harding's Drug Store on 16 May.
- `S-293` / `E-267` → `BUS-104` Farr Brothers market-report continuation across all five Enterprise issues.
- `S-293` / `E-267` → `BUS-029` / `P-044` Theroux Music House at 210 Seventh through 30 May.
- `T-100` → 16 May 1919 Sandy Department Wolf-building alteration item; retained ID, corrected geographic context, ruled out for the target frontage.

## S-294 / E-268 — June 1919 complete monthly local-newspaper visual batch
<!-- 1919 June Enterprise Courier visual review — 2026-09-07 -->

- `S-294` / `E-268` → **56/56** June pages visually verified; bounded 501/503/505/505½ coverage only.
- `S-294` / `E-268` → `BUS-104` Farr Bros. late-June county-claims appearance without address/proprietor.
- `S-294` / `E-268` → `BUS-029` / `P-044` Theroux Music House at 210 Seventh through 27 June.
- `S-294` / `E-268` → 13 June Clem Dollar candidate visually resolved as a non-premises debt/court item; no 505 bridge.
- No building, ownership or Wolf-identity relation created from June no-hit coverage.

## S-295 / E-269 — July 1919 online-exposed monthly visual batch
<!-- 1919 July online Enterprise Courier visual review — 2026-09-07 -->

- `S-295` / `E-269` → **38/38 online-exposed July pages** visually verified; Banner-Courier 17/24/31 Jul. remain `MF-030` retrieval gaps.
- `S-295` / `E-269` → `BUS-029` / `P-044` Theroux Music House at 210 Seventh through 25 Jul.
- `S-295` / `E-269` → `BUS-104` Farr Brothers July market-report continuation without address/proprietor.
- `S-152` / `E-136` → 18/25 Jul. cleaner/dyer repeat re-encountered, not duplicated.
- `S-160` / `E-144` → 11 Jul. Gilbert Miller item re-encountered, not duplicated.
- No target building, ownership or Wolf relation created from bounded July online coverage.

## S-296 / E-270 — August 1919 online Enterprise visual batch
<!-- 1919 August Enterprise visual review — 2026-09-07 -->

- `S-296` / `E-270` → `BUS-029` / `P-044`: Theroux Music House at 210 Seventh through 29 Aug.
- `S-296` / `E-270` → `BUS-104`: Farr Brothers market-report continuation without address/proprietor.
- `S-296` / `E-270` → existing `E-136` / `S-152`: cleaner/dyer repeat set reconfirmed, not duplicated.
- `S-296` / `E-270` → `MF-030`: Banner-Courier 7/14/21/28 Aug. remain manual retrieval gaps.

| S-297 | E-271 | P-398 | BUS-107 | — | 12 Sep. 1919 Enterprise p2: Fesznecker tin/repair shop move from Broadway to building just south of Post Office |
<!-- 1919 September Enterprise visual review — 2026-09-07 -->

<!-- 2026-09-07-session-1910-1925-structural-reconciliation -->
## SM-010 / S-298 / E-272 — corrected 1911 Fifth/Main map and steward structural comparison
- `SM-010` → `S-298` → `maps/sanborn/originals/1911-16 (5th-Main).pdf`: correct November 1911 Sanborn Sheet 16 for the downtown Fifth/Main target frontage.
- `E-272` → `S-149`, `S-298`, `S-021`, `S-033` → `B-002` (also target-frontage context `B-005` / `B-001`): steward visual synthesis rejecting c.1908 as the surviving/current 505 construction date while retaining the 1911–1925 physical-change bracket.
- `SM-007` / `S-020` remains the separate Canemah Sheet 22 geographic-control source.

## S-299 / E-273 — October 1919 Enterprise visual review
<!-- 1919 October Enterprise visual review — 2026-09-08 -->

| Source / evidence | Entity / topic | Scope and limit |
| --- | --- | --- |
| `S-299` / `E-273` | `BUS-029` / `P-044` Theroux Music House | 40/40 October Enterprise pages visually verified; Theroux directly at 210 Seventh on 3/17/31 Oct. No exact 501/503/505/505½ occupant or target physical/property event. October Banner-Courier remains `MF-030`. |
## 1917 ONLINE COMPLETE closeout — 8 September 2026

- `S-253` / `E-227` / `T-102` → 22 Mar. citywide Main Street storeroom scarcity and contemplated blocks; no target occupancy/construction inference.
- `S-300` / `E-274` / `T-101` → `BUS-105`: J. C. Penney/The Golden Rule at **524–526 Main**, 12 Oct.
- `S-301` / `E-275` → November Enterprise 40/40 visual batch.
- `S-302` / `E-276` → December Enterprise 32/32 visual batch.
- `S-303` / `E-277` / `IMG-0767` → formal 1917 all-source ONLINE COMPLETE certification and City photograph compilation.
- `E-277` → `MF-027`, `MF-049`, `MF-051`, `MF-029`, `MF-059`, `MF-060`, `MF-007`.
- `RL-052` → `MF-060`: public online municipal routes exhausted; underlying commission/ordinance/license record is manual.

## 1919 November–December and annual closeout
<!-- 1919 November-December annual online closeout — 2026-09-08 -->

| Source / evidence | Entity / topic | Scope and limit |
| --- | --- | --- |
| `S-304` / `E-278` | `BUS-079`; `B-015` conflict context | 32/32 Nov. Enterprise pages; Staats selling-out ad directly **520–22 Main**; CCHS Dec. catalog says **516 Main**. Preserve conflict. |
| `S-305` / `E-279` | Fifth/Main Portland House context | 32/32 Dec. Enterprise pages; Mr./Mrs. Beck owners, frame structure; no numbered target assignment. |
| `S-306` / `E-280` | 1919 annual status | **ONLINE COMPLETE**; 638/638 online pages visually reviewed; 24 Banner-Courier issues plus restricted/manual records remain callouts. |

## June 1922 Victor Wolf identity control

- `S-308` / `IMG-0768` → visually verified 27 June 1922 *Morning Oregonian* page 4; event reported 26 June; Victor Wolf, Germany, Oregon City Route 6.
- `S-309` → official Oregon Historical Records Index entries for Victor/Victor John Wolf, Clackamas certificate case 1693777, and 1920 intention case 0786; index only, underlying papers not inspected.
- `E-281` → `P-399` Victor John Wolf; strong cross-source identity control from `S-126`, `S-308`, `S-309`.
- `P-399` ↛ `P-035`: no identity merge; different initial and close-dated Oregon City Route 6 / Portland descriptions weigh against it. No `B-###`, `BUS-###` or `T-###` relation created.

<!-- 1912 Jan 19 Courier pages 5-8 visual review — 2026-09-09 -->

| Source / evidence | Entity / topic | Scope and limit |
| --- | --- | --- |
| `S-310` / `E-282` | `BUS-007`; `P-400` Percy Cross; `P-401` A. E. Wilmot | 19 Jan. 1912 p8 directly verifies Harding-drugstore staffing wording; no street number on page. `E-092` supplies separate 5 Jan. 511 Main control, so 511 continuity is cross-source inference only. |
| `S-310` / `E-282` | `P-402` Milton Price | 19 Jan. p7 jury-list wording “Milton Price, pool hall”; no address or proprietor/employee status; no merge to 503/505 pool-hall chains. |
| `S-310` / `E-282` | Farr Bros. same-name lead | 19 Jan. p7 County Poor expenditure of $10; no address/proprietor/business type and no merge to later `BUS-104` or 505 Main. |

## 1918→1925 target-frontage photographic bracket — 9 September 2026
<!-- 2026-09-09-cchs-1918-p267-target-transition -->

| Media/source | Evidence/timeline | Buildings | Meaning |
| --- | --- | --- | --- |
| `IMG-0769` / `S-311` / CCHS `2008.008.009.016` | `E-283` / `T-103` | `B-005`, `B-001`, `B-002` | 1918 predecessor target-row state; 505 false-front change is steward-attributed plus cross-source. |
| `IMG-0770` / `S-312` / CCHS `P‑267` | `E-284` / `T-104` | `B-005`, `B-001`, `B-002` | 1924–1928 changed target-row state. |
| Cross-source | `E-285` + existing `E-020` / `E-272` | `B-005`, `B-001`, `B-002` | Strong inference: material target-frontage replacement/reconfiguration after 1918 and by 1925; exact individual event dates unresolved. |


## S-313 / E-286 — 18 May 1916 Courier page 6 gap resolution
<!-- 2026-09-11-1916-may18-page6-recovery -->

- `S-313` / `E-286` → recovered and visually verified *Oregon City Courier*, 18 May 1916, p. 6.
- `E-286` → P. R. L. & P. Main Street track/pavement surface work only; **no 501/503/505 premises, building, ownership, tenancy or business relation created**.
- Annual coverage consequence: former visual retrieval gap resolved; Courier **254/458** visually verified, next ordinary unreviewed page **8 Jun. p1**.


## S-314 / E-287 — 8 June 1916 Courier complete issue
<!-- 2026-09-11-1916-june08-complete -->

- `S-314` / `E-287` → *Oregon City Courier*, 8 Jun. 1916, **8/8 pages visually verified**.
- Direct address controls: **502 Main** Champion Smith & Telford; **507 Main** Bradley; **509 Main** Brightbill; **511 Main** Harding; **Fifth and Main** Holman/Randall.
- Raasch & Lamb pool/billiards panel remains **unnumbered** and is not mapped to 503/504/505 from this page alone.
- No `B-###`, `BUS-###`, ownership, tenancy, or license relation is created for 503/505 from issue silence.
- Annual coverage consequence: Courier **262/458**, **196** Courier pages remain; next ordinary page **15 Jun. p1**.


## S-315 / E-288 — 15 June 1916 Courier complete issue
<!-- 2026-09-11-1916-june15-complete -->

- `S-315` / `E-288` → *Oregon City Courier*, 15 Jun. 1916, **8/8 pages visually verified**.
- Electric Store / light-power offices → **Andresen Building, 619 Main**, completed-move wording; retained Beaver / 617 footer classified as stale/conflicting copy.
- Richard Petzold / Gustav Freiwald property transfer → Main between Seventh/Eighth; explicitly outside the 503/505 block.
- Direct address controls: **502 Main** Champion Smith & Telford; **507 Main** Bradley; **509 Main** Brightbill; **511 Main** Harding.
- No target-building, ownership, tenancy, or license relation created from 503/505 issue silence.
- Annual coverage consequence: Courier **270/458**, **188** Courier pages remain; next ordinary page **22 Jun. p1**.


## S-316 / E-289 — 22 June 1916 Courier complete issue
<!-- 2026-09-11-1916-june22-complete -->

- `S-316` / `E-289` → *Oregon City Courier*, 22 Jun. 1916, **8/8 pages visually verified**.
- Raasch & Lamb → temporary permit/dispute over removal to the **Andresen Building basement**; **no completed-move inference**.
- Direct controls: **502 Main** Champion Smith & Telford; **507 Main** Bradley; **509 Main** Brightbill; **511 Main** Harding; Fifth/Main Holman/Randall.
- Electric Store → **619 Main** completed-move ad repeated; 617 footer retained as stale/conflicting copy.
- No target-building, ownership, tenancy, or license relation created from 503/505 issue silence.
- Annual coverage consequence: Courier **278/458**, **180** Courier pages remain; next ordinary page **29 Jun. p1**.


## S-317 / E-290 — 29 June 1916 Courier complete issue
<!-- 2026-09-11-1916-june29-complete -->

- `S-317` / `E-290` → *Oregon City Courier*, 29 Jun. 1916, **8/8 pages visually verified**.
- Direct controls: **502 Main** Champion Smith & Telford; **507 Main** Bradley; **509 Main** Brightbill; **511 Main** Harding.
- Raasch & Lamb remains **unnumbered**; Electric Store completed-move ad repeats **619 Main** with stale 617 footer.
- OCR `611 Main` for Harding is superseded by the printed scan.
- No target-building, ownership, tenancy, or license relation created from 503/505 issue silence.
- Annual coverage consequence: Courier **286/458**, **172** Courier pages remain; **June complete**; next ordinary page **13 Jul. p1**.


## S-318 / E-291 — 13 July 1916 Courier complete issue
<!-- 2026-09-11-1916-july13-complete -->

- `S-318` / `E-291` → *Oregon City Courier*, 13 Jul. 1916, **8/8 pages visually verified**.
- Direct controls: **502 Main** Champion Smith & Telford; **507 Main** Bradley; **509 Main** Brightbill; **511 Main** Harding.
- Raasch & Lamb remains **unnumbered**; Electric Store completed-move ad repeats **619 Main** with stale 617 footer.
- OCR `607 Main` for Bradley is superseded by the printed scan.
- No target-building, ownership, tenancy, or license relation created from 503/505 issue silence.
- Annual coverage consequence: Courier **294/458**, **164** Courier pages remain; next ordinary page **20 Jul. p1**.


## S-319 / E-292 — 20 July 1916 Courier complete issue
<!-- 2026-09-11-1916-july20-complete -->

- `S-319` / `E-292` → *Oregon City Courier*, 20 Jul. 1916, **8/8 pages visually verified**.
- Direct controls: **502 Main** Champion Smith & Telford; **507 Main** Bradley; **509 Main** Brightbill; **511 Main** Harding.
- Raasch & Lamb remains **unnumbered**; Electric Store completed-move ad repeats **619 Main** with stale 617 footer.
- Text-layer `505` on page 8 is **505 Division Street**, not 505 Main.
- No target-building, ownership, tenancy, or license relation created from 503/505 Main issue silence.
- Annual coverage consequence: Courier **302/458**, **156** Courier pages remain; next ordinary page **27 Jul. p1**.


## S-320 / E-293 — 27 July 1916 Courier complete issue

- 8/8 pages visually verified.
- Direct controls: **502 Main** Champion Smith & Telford; **507** Bradley; **509** Brightbill; **511** Harding; **619 Main** Electric Store.
- Raasch & Lamb remains unnumbered.
- No 503/505 bridge. July Courier coverage complete.
- Annual consequence: **310/458** Courier pages reviewed; **148** remain; next ordinary page **10 Aug. p1**.


## S-321 / E-294 — 10 August 1916 Courier complete issue

- 8/8 pages visually verified.
- **502 Main** Champion Smith & Telford; **619 Main** Electric Store / Light and Power offices.
- Raasch & Lamb remains unnumbered.
- No 503/505 bridge.
- Annual consequence: **318/458** Courier pages reviewed; **140** remain; next ordinary page **17 Aug. p1**.

| `IMG-0771` CCHS `2008.008.049.037` | `S-322`, `E-295`, `T-105`, `BUS-015`, `B-002` | Exact-dated 1960 Fifth/Main bluff photograph; steward-led enlarged re-review reads vertical 505 sign as **WELLS**. Combined with `S-284`/`E-257`, strong cross-source 1960 Well's Recreation anchor; proprietor/licensee unresolved. |


## S-323 / E-296 — 17 August 1916 Courier complete issue
<!-- 2026-09-11-1916-august17-complete -->

- `S-323` / `E-296` → *Oregon City Courier*, 17 Aug. 1916, **8/8 pages visually verified**.
- Direct controls: **502 Main** Champion Smith & Telford; **619 Main** Electric Store; **Fifth and Main** R. L. Holman.
- Raasch & Lamb remains **unnumbered**.
- Page-3 `505.00` is a **$505 vehicle price**, not 505 Main.
- No `B-###`, `BUS-###`, person, ownership, tenancy, licensing, or target-premises relation is created from 503/505 issue silence.
- Annual coverage consequence: Courier **326/458**, **132** Courier pages remain; next ordinary page **24 Aug. p1**.

## OHS 371N5709 early post-fire frontage — 16 September 2026

| Media/source | Evidence/timeline | Buildings | Meaning |
| --- | --- | --- | --- |
| `IMG-0774` / `S-376` / OHS `371N5709` | `E-350` / `T-106` | `B-005`, `B-001`, `B-002` | OHS 1923–1936 bluff view; steward maps 501/503/505; tentative 503 CAFE / 505 BILLIARDS readings; binary pending due technical connector gap. |
| `S-377` | `E-350` | replacement Elks Lodge context | Official lodge history: predecessor burned 2 Dec. 1922; replacement completed 1923; first meeting 7 Dec. 1923. |
| `IMG-0770` / `S-312` | `E-284` / `T-104` | `B-001` | 15 Sep. enlarged rereview adds a standing-building observation at the later 503 position; address remains cross-source, not readable. |

## 1921 / immediate pre-fire photograph search — 16 September 2026

| Source | Evidence | Meaning |
| --- | --- | --- |
| `S-379` CCFHS `PC050` | `E-351` | Gallery says “Dated April 21, 1921”; image visually reviewed; target 501/503/505 frontage not sufficiently visible; exact exposure-date meaning remains unproved. |
| `S-380` temporary pedestrian bridge | `E-351` | West Linn Historical Society captions 1921; Old Oregon Photos gives c.1922 for same/closely related exposure; preserve as 1921–1922 until provenance resolves. |
| `S-381` OHS `376G0143/0144` | `E-351` | Old suspension-bridge negatives, institutional range 1902–1922; potential pre-fire control, not exact 1921. |
| `S-382` City/Army Corps/ODOT bridge-construction sets | `E-351` | Early-1920s bridge-construction photographs; current online review does not yield a new direct 501/503/505 frontage image. |

## 1912 Cox & Ward Main Street billiard/tobacco business
<!-- 1912 Cox Ward crosswalk — 2026-09-19 -->

| Entity | Source / evidence | Relationship / limits |
| --- | --- | --- |
| `BUS-108` Cox & Ward tobacco / billiard rooms | `S-387` / `E-353` | 9 Feb. 1912 direct Main Street business and dissolution record; exact number and given names unresolved. `RL-053` tests, but does not assume, links to H. H. Smith at 503 or F. D. Cox in 1919. |
## BUS-109 — Oregon City Shoe Store / Justin S. Lageson separation control

| Entity / evidence | Related records | Control |
| --- | --- | --- |
| `BUS-109` Oregon City Shoe Store; `P-403` Justin S. Lageson | `S-389` / `E-355` | Lageson direct proprietor in 1910; store exact 508 Main by 26 Apr. 1912. Keep separate from C. Schoenheinz's Old Reliable Oregon City Shoe Shop at 716 Main and from the unproved 503 shoe-store hypothesis. |
| `S-390` / `E-356` | K. Schoenheinz shoemaker-wanted classified, 10 Sep. 1920 | Visually verified printed K. form; no address/full-name identity bridge. Do not normalize to Karl/Carl/Charles. |


## Schoenheinz family / 503 Main identity work — 19 September 2026

| Person | Related evidence / topic | Relationship / limits |
| --- | --- | --- |
| `P-404` Karl / Carl Schoenheinz | 1911 C. Schoenheinz shoe shop; 1912 father/shoe-business report; 1914 Carl father wording; official Karl/Albertina cemetery adjacency; `S-390` / `E-356` 1920 K. Schoenheinz shoemaker ad | Strong older-generation identity hypothesis and leading older candidate for Book 4 `C. Schoenheinz` at 503. Do not yet equate every C/K/Carl/Charles form or call 503 a shoe store. |
| `P-405` Charles Schoenheinz (younger) | 1912–18 musician chronology; 1916 marriage/band; 1917 Theroux interest | Separate son-generation Charles. Possible 503 C. Schoenheinz identity, but Theroux exact-address control is 519 Main and no independent 503 bridge exists. |
| `P-406` Edward Schoenheinz | Jan. 1912 father/shoe-business report | Confirms family shoe-business context; no 503 address. Keep separate from younger Charles's child Edward in 1917. |

| `E-358` / `S-392` | `BUS-071`, `P-046` | Signed 7 Sep. 1922 ad directly joins Gilbert Miller, Miller's Shoe Store and 419 Main; signed Sep28 Miller’s Store ad repeats address/identity with expanded stock; no 209 Fifth move. |
| `E-126` / `S-141` September supplement | `BUS-077`, `T-035` | 14/28 Sep. billiards merchant lists; exact address still unresolved. |

| `BUS-111` Schoenheinz Shoe Repair Shop | `E-359` / `S-393` | Sep29 1922 Pacific Highway Garage Building advertisement; proprietor and number not printed. Family profiles are candidates/context, not proved ownership. |

| `E-126` / `E-181` / `S-141` October extension | `BUS-077` / `BUS-089`; `T-035` | October5/12 p8 unnumbered roster controls; no503/505 or shared-ownership assignment. |

| `E-126` / `E-181` / `S-141` October19 issue | `BUS-077` / `BUS-089`; `T-035` | Sequence8 unnumbered roster; literal October12 header retained with October19 estate/fiction controls. No503/505 or shared-owner inference. |

| E-126/E-181/S-141 October26 | BUS-077/BUS-089; T-035 | p8 unnumbered roster; no target address/identity inference. |
| E-358/S-392 October26 | BUS-071/P-046; T-036 | p2 Miller419 Main reaffirmation; p4 Overtire209 Fifth separate. |

## November 1922 public-work control

| Evidence | Sources | Timeline / lead | Scope |
| --- | --- | --- | --- |
| E-360 | S-394, S-395 | T-110; RL-026 | Original Block4 alley Main–Water completion/acceptance reports and Water Street Seventh–Fifth proposal; block context only, no individual building, business, person, title or private-completion assignment. |

### November9 1922 Miller advertising control

November9 1922 Banner-Courier p8, original visually verified15 November2026: MILLER’S SHOE STORE,419 Main, everyday shoes/rubbers/gloves and expert shoe repairing. Adds a dated advertising control to E-358/S-392 (BUS-071/P-046/T-036); no proprietor signature in this ad, new move/opening date, pre-fire numbered premises or private building completion. Capture `evidence/source-captures/2026-11-15-1922-november09-10-content-review.md`.

### November16 Miller address control

November16 1922 Banner-Courier p8 visually verified15 November2026 repeats Miller’s Shoe Store419 Main, footwear/gloves and expert shoe repairing (E-358/S-392; BUS-071/P-046/T-036). No fresh proprietor signature, move/opening date or pre-fire number. P3 separately prints Portland Overtires209 Fifth/Hugh Moynagh; not Miller. Capture `evidence/source-captures/2026-11-15-1922-november16-partial-save.md`.


### November 23 dated controls

23 November 1922 Banner-Courier p3 visually verified 17 November 2026 repeats Miller’s Shoe Store, 419 Main, everyday footwear/gloves and expert shoe repairing (E-358/S-392; BUS-071/P-046/T-036). No fresh signature, move date, pre-fire number or private-building completion. Capture: evidence/source-captures/2026-11-17-1922-november16-23-visual-review.md

23 November 1922 Banner-Courier p6 visually verified 17 November 2026 repeats the Block 4 alley Main–Water notice with the already-past November 10 hearing date (E-360/S-394/T-110). No rescheduling or final acceptance resolution follows. Capture: evidence/source-captures/2026-11-17-1922-november16-23-visual-review.md


### Doolittle & Son November 1922 anchor

BUS-112 ↔ E-361 ↔ S-396 ↔ T-111. Original grocery ad at 509 Main, phone 74; no person or building ID assigned. Capture: `evidence/source-captures/2026-11-17-1922-november16-23-visual-review.md`.


### November 30 Miller advertising control

30 November 1922 Banner-Courier p2 visually verified 17 November 2026 repeats Miller’s Shoe Store, 419 Main, everyday footwear/gloves and expert shoe repairing; no fresh signature, move date or pre-fire number (E-358/S-392; BUS-071/P-046/T-036). Capture: evidence/source-captures/2026-11-17-1922-november24-30-visual-review.md


### McAnulty & Barry source integration

BUS-113 ↔ E-362 ↔ S-397 ↔ T-112; earlier merchant list S-141. No1922 address/person/building ID asserted; later714 Main remains a lead.


## December 1922 integration

E-360/S-398/T-110 Block4 assessment; E-363/S-399/BUS-074/T-113 RedFront; E-364/S-400/BUS-088/P-106/T-114 Newton restaurant; E-365/S-401/S-402/B-019/BUS-114/P-407/P-408/P-409/T-115 Gambrinus/annex; E-366/S-403/B-020/BUS-115/T-116 bank; E-367/S-404/BUS-116 auto corner. No target physical-continuity inference from an address or trade name.


E-368 ↔ S-405 ↔ BUS-117: 504 Main grocery ad December28; person/building identity not asserted.

### 503 May 2000 survey

S-406 ↔ E-369 ↔ B-001 / BUS-004 / P-007 / P-008. The owner field is a dated survey snapshot. The source also preserves secondary Kwality chronology and the unresolved 1926 citation.

## 1915 Enterprise through September

| Evidence and sources | Connected records | Result |
| --- | --- | --- |
| `E-370` / `S-407`; `E-373` / `S-408` | `T-118` | Paving sequence and assessment, 87 inspected pages. |
| `E-371` / `S-407`, `S-408`, `S-298` | `SM-010`, `B-021`, `BUS-118`, `P-410`, `T-117` | 426 Main site and separate market location. |
| `E-372` / `S-407`, `S-120` | `B-004`, `BUS-028`, `P-043`, `P-411`, `T-018` | July 30 iron-incident corroboration with differing damage wording. |

## October 1915 Enterprise

| Evidence / source | Related IDs | Finding |
| --- | --- | --- |
| `E-374` / `S-409` | `IMG-0866–IMG-0905` | 40 original pages, public works and property controls. |
| `E-375` / `S-409` | `BUS-103`, `P-396`, `T-119` | Fashion Stable on Main between Fourth and Fifth by October 8. |

## 1915 year-end Enterprise

| Evidence / source | Related IDs | Finding |
| --- | --- | --- |
| `E-376` / `S-410` | `IMG-0906–IMG-0981` | Final 76 scans, municipal, folio and licensing controls. |
| `E-377` / `S-410`, `S-123`, `S-122` | `B-003`, `B-004`, `BUS-027`, `BUS-028`, `BUS-030`, `BUS-103`, `P-042`, `P-045`, `P-396`, `T-120` | Independent year-end business locators and corrected January 8 initials. |

| `E-378` / `S-247` | `B-021`, `BUS-118`, `P-410`, `P-412`, `T-121` | Reported January 1917 purchase corroborates the 1915 Foster ownership record. |

### November 28, 2026 — 1921 weekly Enterprise visual review

- `S-035` / `E-028` / `P-027` / `BUS-021` / `B-002` — April 29 p5 adds the explicit 505½ Main form.
- `S-411` / `E-379` / `P-413` / `RL-054` — March 11 p8 reports Sven Olson's interest in an unnumbered Main Street pool hall.

### June and July 1921 Enterprise
- S-035 / E-028 → P-027, BUS-021, B-002. Eight named 505½ Main ads and one unsigned optical ad.
- S-412 / E-380 → Anderson rooming-house barn fire, Main between Fourth and Fifth. Compare E-116 and the 1917 lower Main rooming-house report.
- S-413 / E-381 → Henry Strebig, Sixth and Main market improvements. Compare E-116 and S-034 for neighboring address controls. [Checkpoint](../evidence/source-captures/2026-11-28-1921-enterprise-second-pass-through-july.md).

### September 1921 newspaper review

- `E-382` / `S-414` / `T-124` → `BUS-074` / `B-003` (historic address context). Red Front at 507 Main on September 22.
- `E-383` / `S-415` / `T-125` → `SM-008` (later comparison). Odd Fellows reported on Main between Fifth and Sixth.
- `E-028` / `S-035` → `BUS-021` / `P-027` / `B-002`. Three signed September 505½ Main ads.
- [September checkpoint](../evidence/source-captures/2026-11-28-1921-enterprise-second-pass-through-september.md)

### Early October 1921 newspaper review

- `E-028` / `S-035` → `BUS-021` / `P-027` / `B-002`. October 7 p3 prints **505½ Main St., Opposite Postoffice**.
- `E-384` / `S-416` → Estacada pool-hall reference. Compare the Oregon City clothing-store address evidence in `E-382` / `S-414`.
- [October 7 and 14 checkpoint](../evidence/source-captures/2026-11-28-1921-enterprise-second-pass-through-october-14.md)


### November 1921 newspaper review

- E-028 / S-035 → BUS-021 / P-027 / B-002: November 4 p5 and November 18 p3.
- E-385 / S-417 → BUS-119 / P-414 / P-415: Sixth and Main; no 505 association.


### December 2–9, 1921 newspaper review

- E-028/S-035 → BUS-021/P-027/B-002: December 2 p3 and December 9 p6 exact-address corroboration.
- E-386/S-418/S-419 → E-384/S-416: Estacada geographic exclusion only; not an association with BUS-074 or B-002/B-003.


### December 16–30, 1921 review

- E-028/S-035 → BUS-021/P-027/B-002: December 16, 23 and 30 p3.
- E-386/S-420 → E-384: Estacada Red Front repurchase, not Oregon City.
- E-387/S-421/S-422: citywide regulatory discussion; no numbered pool hall or barber premises established.
- E-388/S-423: Price Bros Seventh/Main geographic control; no parcel linkage.


### January 1920 annual audit

- E-389/S-424 → BUS-028; planned Price Brothers/Methodist project, numbered address unresolved.
- E-390/S-425 → BUS-120/P-416/P-417; Home Restaurant business transfer, address unresolved.

### February 1920

- E-391 / S-426 → BUS-120 / P-418 / P-419; compare E-390/S-425/P-416, identity unresolved.
- E-135 / S-150 → February 13 p5 reinspection, no new independent source or address.

- E-039 / S-037, S-427, S-428 → B-002: single 505 Main classified, three verified dates; seller unidentified.
- E-392 / S-034, S-429, S-430 → BUS-120: dated 513 Main evidence and inferred conversion site, no 503/505 attribution.

- `E-171` / `S-431`, `S-432`, `S-433` and `E-393` / `S-434` → `B-002` / `P-001`: 1913 fire and January roof denial, exact-number attribution by inference.
- `S-435` → `E-103`: same-day regional unequated address report.

- `E-394` / `S-436` → `B-001`: February 1906 exact storefront address; later 1908 anchor remains valid.

### September–October 1920 Enterprise

- E-398/S-443: Harding city hall proposal, compare P-001/E-096 but no established identity or parcel.
- E-399/S-444: Rohrberg foundry; compare E-392/BUS-120/P-419 without merging identities.
- E-400/S-445–446 → BUS-028; compare E-389/E-388, no B-004 association for new premises established.
- E-401/S-447 → BUS-106/P-397; compare E-263–267, no exact 1920 street number.

### November–December 1920

- E-402/S-448 → P-420/P-421; compare E-392/E-399/BUS-120/P-419, no identity merger.
- E-403/S-449: unnumbered pool hall; compare E-135/S-150 without merging premises.
- E-404/S-450 → BUS-028; E-405/S-451 → P-422 and BUS-028 building context, exact store entrance number unresolved.
- E-406/S-452 → P-423, New Brunswick restaurant proprietor; no target address.

- `E-407` / `S-453` / `T-126` → `P-001` and candidate `B-002`: official December 31 Harding permit revocation; the building number is inferred. `S-454` controls the January council session date for `E-393`, not the reported refusal itself.

- `E-408` / `S-455` / `S-456` / `T-127` → `B-001` / `BUS-018` / `BUS-121`: reported final day and announced future store, not proof of opening or construction.
