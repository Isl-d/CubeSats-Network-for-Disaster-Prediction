# Verification report

> **Files since reorganised:** `references/raw/seed_papers.md` and `related_work.md` are now `references/LITERATURE.md`, `special_issue.md` is in `docs/`, and the outdated raw `.bib` files were removed. A later test compile of all 108 entries with Tectonic/BibTeX succeeded.

Independent verifier pass, 2026-12-02. Files covered: `references/references.bib`, `references/raw/seed_papers.md`, `references/raw/related_work.md`, `references/raw/special_issue.md` and `datasets/DATASETS.md`.

## Method

1. **Metadata.** The bib was parsed with a brace-aware script. Every DOI was then queried one at a time with about 1 s between calls: Crossref `api.crossref.org/works/<DOI>` first, then DataCite `api.datacite.org/dois/<DOI>` when Crossref returned 404 (Zenodo, NASA, CDS, NCEI, Dagstuhl, SmallSat and arXiv DOIs). For each entry the script compared:
   - first-author surname and the full surname sequence,
   - author count (skipped when the bib uses `and others`),
   - year (issued or print),
   - container title, volume, issue, pages and title.

   arXiv-only entries were checked against the `citation_*` meta tags on `arxiv.org/abs/<id>`. Non-DOI URLs were HEAD-checked.
2. **Claims.** Abstracts came from the Semantic Scholar Graph API (44 papers), arXiv abstract pages, Dagstuhl DROPS (OrbitalBrain) and USU DigitalCommons (Phi-sat-2). Mission facts not in the abstracts were checked with web search (Kanyini press release, Open Cosmos/Ubotica HAMMER pages). Claims were compared sentence by sentence.
3. **Datasets.** All 37 URLs in DATASETS.md were checked with `curl -sIL`, and failures were retried with GET. Sizes and licenses came from these primary sources:
   - the Zenodo REST API (`/api/records/<id>`),
   - the HuggingFace API (card license, `treesize`),
   - the GitHub API and README,
   - the CDS/EWDS STAC catalogue (`license` link),
   - the NCEI landing page,
   - NASA CMR (`CollectionCitations`).

   Dataset DOIs were resolved through doi.org.
4. **Venue.** One fetch of the ScienceDirect special-issue page, one web search and one check of the myhuiban aggregator. No further attempts.
5. **BibTeX validity.** Brace balance, duplicate keys, non-ASCII characters, and unescaped `& % # _` outside `url`/`doi` were checked by script. No TeX installation was available, so no bibtex/pdflatex compile was run.

## Summary counts (references.bib, 108 entries)

| Status | Count | Notes |
|---|---|---|
| Verified, no change | 86 | Metadata matches Crossref (82 DOIs), DataCite (11 DOIs), arXiv pages or the hosting URL |
| Corrected | 15 | Entries listed in the table below; now match the source |
| Flagged, unresolved metadata | 7 | hersbach2020era5, delforge2025emdat, grotte2022hypso1, azami2021kitsune, c3s2023era5single, cems2024glofashist, rijlaarsdam2023cognisat6 (see "Needs human attention") |
| Removed | 0 | |

BibTeX checks: 108 unique keys, 0 duplicates, 0 non-ASCII characters, braces balanced, special characters macro-escaped (`{\AE}`, `{\v{z}}`, `{\r{u}}`, `{\o}`, `{$\Phi$}`). One `and others` remains (`hersbach2020era5`, 43 authors). The other five (`tellman2021gfd`, `kratzert2023caravan`, `karasante2025seasfire`, `dewangan2022figlib`, `gupta2019xbd`) were expanded from Crossref or arXiv.

All 42 "Paper to cite" keys in DATASETS.md exist in references.bib, as do all keys in seed_papers.md and related_work.md.

## Corrections

### references.bib

| Key | Field | Old -> New | Source |
|---|---|---|---|
| nasa2021firmsmodis | title, note | "MODIS Collection 61 Hotspot / Active Fire Detections MCD14DL distributed from NASA FIRMS" -> "MODIS/Aqua Terra Thermal Anomalies/Fire locations 1km FIRMS NRT (Vector data), Collection 61 (MCD14DL)". Added a note that the DataCite title is wrong. **The DOI is correct.** It resolves to Earthdata `lancemodis-mcd14dl-6.1nrt` (MODIS), and the DataCite record has the right creator and publisher (MODIS team, LANCE MODIS). Only DataCite's title field carries a copy-paste VIIRS NOAA-21 title. | doi.org redirect; earthdata.nasa.gov catalog page; DataCite API |
| chabra2026orbitalbrain | booktitle (+editor, address, note) | "Networked and Intelligent Network Systems (NINeS 2026)" -> "1st New Ideas in Networked Systems (NINeS 2026)". Added editors Argyraki & Panda. | DROPS page BibTeX |
| bountos2024kurosiwo | author order; booktitle | Karavias (4th) / Karasante (5th) -> Karasante (4th) / Karavias (5th). booktitle -> "Advances in Neural Information Processing Systems 37 (NeurIPS 2024), Datasets and Benchmarks Track" | Crossref 10.52202/079017-1204 |
| xu2024sen2fire | entry type, doi, booktitle, pages | @misc with the Zenodo DOI -> @inproceedings, IGARSS 2024, pp. 239--243, doi 10.1109/IGARSS53475.2024.10641441. The Zenodo DOI moved to the note. | arXiv:2403.17884 page (journal DOI); Crossref |
| hansch2022spacenet8 | doi, pages, booktitle | Added doi 10.1109/CVPRW56347.2022.00153 and pages 1471--1479 (Crossref; CVF PDF numbers it 1472-1480). booktitle -> "2022 IEEE/CVF ... Workshops (CVPRW)" | Crossref search; CVF page meta |
| nasa2023tropics03l1b | author, publisher, note | GES DISC as corporate author -> "Blackwell, William J." (creator), publisher GES DISC, Greenbelt MD, release 2023-10-01 | NASA CMR UMM `CollectionCitations` |
| gahtan2024ibtracs | author given names; title | Initials -> full names (incl. "Schreck, III, Carl J."). "Version 4r01" -> "Version 4.01" (NCEI's "Cite as" wording) | NCEI landing page |
| knapp2010ibtracs | title; number | "...: Unifying tropical cyclone best track data" -> "...: Unifying Tropical Cyclone Data". Added number 3 | Crossref title + subtitle |
| tellman2021gfd | author; number; pages | "Tellman and others" -> 8 authors. Added number 7870, pages 80--86 | Crossref |
| kratzert2023caravan | author | "and others" -> 12 authors | Crossref |
| karasante2025seasfire | author; volume; pages | "and others" -> 6 authors. Added volume 12, article 368 | Crossref |
| dewangan2022figlib | author | "and others" -> 8 authors | Crossref |
| gupta2019xbd | author | "and others" -> 9 authors | arXiv:1911.09296 |
| ghorbanzadeh2022landslide4sense | pages | Added 1--17 | Crossref |
| merchant2025aicubesat | note | "92% ... not verified" -> the abstract confirms 3 prototypes and 92% flood-detection accuracy. The 10-min figure is still unverified. | Semantic Scholar abstract |

### Claim corrections: seed_papers.md

| # / key | Old claim (problem) | New claim | Source |
|---|---|---|---|
| 1 merchant2025aicubesat | "3 prototypes / 92% / 10 min" all unconfirmed; "SMS/email alerts"; "high-school" | 3 prototypes and 92% **verified**. 10 min, SMS/email alerts and "high-school" marked **UNVERIFIED** | abstract |
| 2 mateogarcia2021worldfloods | "run on low-cost onboard hardware" (could be read as in-orbit) | Ran on the PhiSat-1 accelerator hardware on the ground. In-orbit results are the separate 2023 paper | abstract |
| 3 ruzicka2022ravaen | "runs on small-satellite hardware" (overstated) | Tested on resource-limited hardware that *simulates* onboard deployment, **not flown** | abstract |
| 4 herec2026sttormcd | generic | Added VAE + triplet loss and +35 pp AURC/AUPRC vs RaVAEn. HiT-Prithvi follow-up **verified** (arXiv:2601.13751) | abstract; arXiv |
| 5 lu2024kanyini | "6U", "16% / 69% / 500x" presented as paper results | Labelled **emulation, pre-launch**. Numbers attributed to the UniSA press release (not in the abstract). "6U" UNVERIFIED | abstract; EurekAlert/ScienceDaily (via search) |
| 6 azami2021kitsune | "Onboard CNN wildfire classification on KITSUNE 6U" (implies in-orbit) | Raspberry Pi proof of concept. **Ground** functional/environment tests, 95% ground-test accuracy. 6U verified | abstract |
| 7 razmi2024onboardfl | "satellite clusters" framing | Intra-orbit ISL FL, about 7x convergence and 10x communication reduction | abstract |
| 10 chabra2026orbitalbrain | "merges them over ISLs" | 1.52-12.4x **verified**. ISL merging not in the abstract -> **UNVERIFIED** | DROPS abstract |
| 11 yang2026crosatfl | "laser-linked clusters ... not verified" | **VERIFIED**: the abstract names laser ISLs (LISLs) and LISL-feasible clusters. Added >100x fewer GS communications and ~6x lower GS transmission energy | abstract |
| 12 puppala2026fnhfl | "higher-shell" vague | LEO/MEO/GEO-HEO roles stated. Experiments on **simulated** constellations | arXiv abstract |
| 13 mousist2026beyonddetection | implied onboard | Proof of concept on the **engineering model** of an in-orbit platform, not in orbit | arXiv abstract |

Rows 8 (FedLEO) and 9 (Han et al.) were checked against their abstracts and are accurate as written.

### Claim corrections: related_work.md

25 entries were checked against their abstracts.

**Accurate as written (14):** kodheli, denby2020orbitaledge, denby2023kodan, furano, giuffrida2022phisat1, labreche, meoni, thangavel, boquet, doroshkin, razmi2022groundfl, elmahallawy2022asyncfleo, shi2024satfel, handley.

**Also accurate:** chaudhry, nearing, huot, kondylatos, kim2019, lam2023graphcast, blackwell2018tropics, yin2025, zhai2024.

**Corrected:**

| Key | Problem | Fix | Source |
|---|---|---|---|
| giuffrida2020cloudscout | "flown on Phi-Sat-1" (the paper is pre-flight) | Pre-flight paper; 92% / 1% FP on emulated S2 data | abstract |
| grotte2022hypso1 | "low-latency onboard processing" implied demonstrated | Mission-design paper with simulated latency; 6U | abstract |
| mateogarcia2023inorbit | platform "D-Orbit/Unibap" stated as fact | In-orbit claim verified; platform names flagged UNVERIFIED (not in abstract) | abstract |
| melega2025phisat2 | "6U", app list partial | Six apps listed exactly as in the abstract. "6U" UNVERIFIED | USU abstract |
| rijlaarsdam2023cognisat6 | "fire detection ... with ISL alerting" | Pre-launch paper. HAMMER ISL confirmed (Open Cosmos/Ubotica). The paper's fire/ISL content is UNVERIFIED (ESA PDF SSL error) | web search |
| zilberstein2025onboardinference | implied results | The abstract is future-tense ("will demonstrate"), so it should not be cited as in-orbit results | arXiv abstract |
| fernandez2021loradisaster | "On-demand CubeSat LoRa payload" | IoT sensors trigger spaceborne instruments; MAC/density study. The abstract does not say CubeSat | abstract |
| razmi2022onboardfl | bare | Added 29x speed-up, 8x traffic, MEO parameter server | abstract |
| so2022fedspace | "191 Planet satellites" | Not in the abstract -> UNVERIFIED. Added the 1.7 days (38.6%) training-time reduction | arXiv abstract |
| ghorbanzadeh row | Key `ghorbanzadeh2022landslide4sense` was attached to the JSTARS competition title | Key -> `ghorbanzadeh2022l4scompetition`. Overlap note updated | Crossref |

### Dataset corrections: DATASETS.md

| Dataset | Field | Old -> New | Source |
|---|---|---|---|
| OPS-SAT case | License | "CC BY-NC-SA 4.0 (per search summary)" -> **CC BY 4.0** (both train and test records) | Zenodo API 6524750, 10301862 |
| OPS-SAT case | Size | "small" -> 105 MB train + 25 MB test | Zenodo API |
| Landslide4Sense | License | "Data license unknown" -> **CC BY 4.0** | Zenodo API 10463239 |
| Landslide4Sense | Size / access | "GB unknown; IARAI cloud links" -> 3.1 GB. Use Zenodo, because the IARAI cloud links timed out | Zenodo API; curl |
| Sen2Fire | Paper to cite | arXiv only -> IGARSS 2024 paper (doi:10.1109/IGARSS53475.2024.10641441). Size 6.35 GB, CC BY 4.0 confirmed | arXiv; Crossref; Zenodo API |
| Kuro Siwo | Size | "GB size unknown" -> HF GeoTIFFs repo ~1.0 TB. License CC BY confirmed (README; HF card CC BY 4.0) | HF API treesize; GitHub README |
| WorldFloods v2 | Size | 102 GB confirmed (HF treesize 102.0 GB). CC BY-NC 4.0 and ungated confirmed. The "flown on D-Orbit/Phi-Sat-class hardware" claim was replaced with a pointer to `mateogarcia2023inorbit` | HF API |
| NASA FIRMS | DOI note | Note added: the DOI is correct but its DataCite title is wrong | doi.org; Earthdata |
| IBTrACS | License / citation | WDC full and open access + WMO Res. 40 **verified**. Registration is "optional". Citation version is 4.01 | NCEI page |
| ERA5 | License | CC BY 4.0 **verified** | CDS catalogue API |
| GloFAS | License | "CEMS-FLOODS datasets licence" verified | EWDS catalogue API |
| Caravan, SeasFire, STTORM-CD | Size / license | Confirmed (24.8 GB v1.6 / 43.9 GB / 3.2 GB; all CC BY 4.0) | Zenodo API |
| CelesTrak | Note | "5-digit catalog numbers ran out 2026-07-11" **verified** | celestrak.org/NORAD/elements |
| Header | Key source | `references/raw/datasets.bib` -> merged `references/references.bib` | |

## Dataset link check (2026-12-02)

| URL | HTTP | Notes |
|---|---|---|
| https://huggingface.co/datasets/isp-uv-es/WorldFloodsv2 | 200 | |
| https://github.com/spaceml-org/RaVAEn | 200 | |
| https://drive.google.com/drive/folders/1VEf49IDYFXGKcfvMsfh33VSiyx5MpHEn | 200 | |
| https://zenodo.org/records/14891438 | 403* | *Zenodo blocks curl; API `/api/records/14891438` OK, published |
| https://github.com/kopooli/STTORM-CD | 200 | |
| https://disc.gsfc.nasa.gov/datacollection/TROPICS03BRTTL1B_1.0.html | 200 | Redirects to /datasets/TROPICS03BRTTL1B_1.0/summary |
| https://www.planet.com/markets/education-and-research/ | 200 | Redirects to /industries/education-and-research/ |
| https://github.com/cloudtostreet/Sen1Floods11 | 200 | |
| https://github.com/Orion-AI-Lab/KuroSiwo | 200 | |
| https://registry.opendata.aws/spacenet/ | 200 | |
| https://developers.google.com/earth-engine/datasets/catalog/GLOBAL_FLOOD_DB_MODIS_EVENTS_V1 | 200 | |
| https://ewds.climate.copernicus.eu/datasets/cems-glofas-historical | 200 | |
| https://zenodo.org/records/15529786 | 403* | API OK (Caravan v1.6) |
| https://huggingface.co/datasets/DarthReca/california_burned_areas | 200 | CDLA-Permissive-2.0, 103.6 GB confirmed |
| https://zenodo.org/records/10881058 | 403* | API OK (Sen2Fire) |
| https://www.kaggle.com/datasets/fantineh/next-day-wildfire-spread | 200 (GET) | HEAD returns 404; GET 200 |
| https://zenodo.org/records/13834057 | 403* | API OK (SeasFire v0.4) |
| https://firms.modaps.eosdis.nasa.gov/ | 200 | |
| https://www.hpwren.ucsd.edu/FIgLib/ | 200 | |
| https://www.ncei.noaa.gov/products/international-best-track-archive | 200 | |
| https://www.nhc.noaa.gov/data/#hurdat | 200 | |
| http://agora.ex.nii.ac.jp/digital-typhoon/dataset/ | 200 | Redirects to https |
| https://github.com/kitamoto-lab/digital-typhoon | 200 | |
| https://podaac.jpl.nasa.gov/CYGNSS | **timeout** | HEAD and GET both timed out. CYGNSS L2/L3 DOIs resolve to Earthdata. Retry from another network |
| https://github.com/iarai/Landslide4Sense-2022 | 200 | README data links (cloud.iarai.ac.at) **timed out**. Use Zenodo 10463239 |
| https://xview2.org/dataset | 200 | |
| https://zenodo.org/records/6524750 | 403* | API OK (OPS-SAT case) |
| https://www.emdat.be/ | 200 | |
| https://www.gdacs.org/ | 200 | |
| https://mapping.emergency.copernicus.eu/activations/ | 200 | |
| https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels | 200 | |
| https://api.waterdata.usgs.gov/ | 200 | |
| https://earthquake.usgs.gov/data/comcat/ | 200 | |
| https://celestrak.org/NORAD/elements/ | 200 | |
| https://celestrak.org/usage-policy.php | 200 | |
| https://www.space-track.org/ | 200 | |
| https://api.planet.com | 200 | |

Dataset DOIs resolved via doi.org (all 302 to the correct landing page):
- ISM5R87IWDRO, 239QXXSBUD41, TTY6ML9GMSDN (TROPICS)
- CYGNS-L2X32, CYGNS-L3X32
- DIAS.664
- DVN/I0LTPH (EM-DAT)
- cds.adbb2d47, cds.a4fdd6b9
- 82ty-9e16 (IBTrACS)
- FIRMS MCD14DL
- zenodo.10301862

## Needs human attention

1. **Venue (special_issue.md).** The ScienceDirect page is still 403. Journal (EAAI), guest editors (Kulkarni, Siarry), window 2026-10-01 to 2027-06-15 and article type "VSI: EAAI_IoT Disaster Mgmt" are consistent across the aggregator and search snippets, but remain **UNCONFIRMED** on the official page. The Guide for Authors was not retrieved. Someone should open both in a browser.
2. `hersbach2020era5`: still `and others` (43 authors). Expand only if the reference style needs it.
3. `delforge2025emdat`: the bib has "Lanfredi Sofia, Cinzia", while Crossref has family = "Sofia", given = "Cinzia Lanfredi". Check the published PDF.
4. `grotte2022hypso1`: Crossref spells the name "Grotte". The bib's `Gr{\o}tte` (Grøtte) is believed correct, but confirm on IEEE Xplore.
5. `azami2021kitsune`: Crossref lists "KITSUNE" as a group author. The bib has `{KITSUNE Team}`. Decide whether to keep it.
6. `c3s2023era5single` (bib 2023 vs DataCite 2018) and `cems2024glofashist` (bib 2024 vs DataCite 2019, creator Zsoter): use the exact "how to cite" text from the CDS/EWDS pages. The STAC API did not expose it.
7. Unverified numeric or mission claims (marked in the .md files):
   - Merchant "10 min", SMS/email alerts and "high-school"
   - Kanyini 16% / 69% / 500x (press release only) and "6U"
   - FedSpace "191 Planet satellites"
   - OrbitalBrain "over ISLs"
   - Phi-sat-2 "6U"
   - CogniSAT-6 paper content (ESA ASTRA PDF: SSL certificate error)
   - D-Orbit/Unibap platform names in `mateogarcia2023inorbit`
8. `rijlaarsdam2023cognisat6`: the ESA URL fails TLS from here. Check that it opens in a browser.
9. **Stale raw bibs.** `references/raw/seed_papers.bib`, `related_work.bib` and `datasets.bib` were out of scope and **not** updated. They still contain the old metadata (e.g. the OrbitalBrain booktitle, the arXiv-only Sen2Fire, `and others`, the old L4S key mapping). Use only `references/references.bib`.
10. Licenses still unknown or assumed in DATASETS.md:
    - Sen1Floods11, RaVAEn data, Global Flood Database, FIgLib, Digital Typhoon size
    - SpaceNet 8 (SN8-specific), xBD (non-commercial CC per secondary sources)
    - HURDAT2 / USGS (public domain assumed)
    - CelesTrak usage-policy text (page loads, but the text was not parsed)
11. Optional: several journal entries lack `number` (issue) fields that Crossref has (WorldFloods, RaVAEn, STTORM-CD, Portalés-Julià, landsea2013 no.10). This is harmless for most styles.
