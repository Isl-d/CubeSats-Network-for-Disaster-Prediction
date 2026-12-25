# Target venue: special issue "IoT in Disaster Management"

Checked 2026-12-02. ScienceDirect (sciencedirect.com) returned HTTP 403 / a Cloudflare block for every direct fetch: the special-issue page, the journal's special-issues list and the Guide for Authors. The details below come from web-search snippets of the official page, a third-party aggregator (myhuiban.com) that copies the call, and Elsevier's journal shop page (shop.elsevier.com), which did load. **Someone should open the official page in a normal browser and confirm everything marked UNCONFIRMED or "secondary".**

**Verifier re-check (2026-12-02):** the official SI page still returns HTTP 403 to automated fetches, and a web search found no other primary source. The myhuiban.com aggregator (last updated 2026-07-01) still shows the same guest editors, the window 2026-10-01 to 2027-06-15 and the article type "VSI: EAAI_IoT Disaster Mgmt". All official-page items stay **UNCONFIRMED**.

## Summary

| Item | Value | Status |
|---|---|---|
| Special issue URL | https://www.sciencedirect.com/special-issue/337512/iot-in-disaster-management | URL given by team; page blocked (403) |
| Journal | **Engineering Applications of Artificial Intelligence (EAAI)**, Elsevier, ISSN 0952-1976 | Confirmed by a web-search snippet of the SI page and the aggregator; ISSN confirmed on shop.elsevier.com |
| Impact factor | 9 (5-year IF also 9), as shown on shop.elsevier.com | Confirmed (Elsevier page) |
| Guest editors | Dr. **Anand Kulkarni**, MIT World Peace University, Pune, India; Prof. **Patrick Siarry**, Université Paris-Est Créteil Val de Marne, Créteil, France | Secondary (aggregator + search snippet); official page UNCONFIRMED |
| Submission window | Open 2026-10-01 to **2027-06-15** | Secondary (aggregator + search snippet); UNCONFIRMED on official page |
| Submission deadline | **15 June 2027** | Secondary; UNCONFIRMED |
| Article type to select in Editorial Manager | **"VSI: EAAI_IoT Disaster Mgmt"** | Secondary (aggregator); UNCONFIRMED |
| Guide for Authors | https://www.sciencedirect.com/journal/engineering-applications-of-artificial-intelligence/publish/guide-for-authors (elsevier.com/journals/engineering-applications-of-artificial-intelligence/0952-1976/guide-for-authors returns a 301 redirect to https://www.sciencedirect.com/science/journal/09521976/publish/guide-for-authors) | Redirect confirmed; contents UNCONFIRMED (403) |

## Scope / topics (as listed in the call, from the aggregator copy)

The call says common natural disasters include wildfires, rainfall, earthquakes, landslides, floods, volcanic eruptions and cyclones (from a search snippet of the official page). Listed topics, which are not exhaustive:

- Digital Twin for the prediction of landslides
- Digital Twin for the prediction of flood rises and gradient
- IoT for Structural Health Monitoring
- AI and ML Algorithms in IoT
- Big Data Analytics for Disaster Management
- **CubeSats Network for Disaster Prediction**, which is the exact title of our paper and an explicit SI topic
- Machine Learning enabling Early Warning
- IoT for Surveillance and Monitoring
- IoT in Early Warning
- IoT for Post Disaster Efficient Resource Management

## EAAI author requirements (confirmed on shop.elsevier.com journal page)

According to Elsevier's page, papers that do not meet these conditions are **desk-rejected without review**:

1. The abstract must state clearly **which part is the AI contribution and which part is the engineering application**.
2. **Undefined acronyms are not allowed in the title or the abstract.** For our title, "CubeSats" and "IoT" may need care in the abstract.
3. Papers **must be formatted in single-column format**.
4. Work should be **validated on public data sets** so results can be reproduced. Possible datasets for us include Sen1Floods11, WorldFloods, Next Day Wildfire Spread, Landslide4Sense and TC intensity datasets (see datasets/DATASETS.md).

Also:
- New metaphor-based metaheuristics are "very rarely accepted".
- Journal scope: "an international forum for rapid publication of work describing the practical application of AI methods in all branches of engineering."

## Template / reference style

| Item | Finding | Status |
|---|---|---|
| LaTeX template | Elsevier `elsarticle` class, the standard for Elsevier journals; EAAI requires a single-column layout (`\documentclass[review]{elsarticle}` or `preprint`) | Template class UNCONFIRMED for EAAI specifically; single-column confirmed |
| Reference style | A third-party citation-style guide (cloudfront-hosted "EAAI citation style") shows **author-year (name, year)** citations, for example (Blake, 2004), which suggests `elsarticle-harv.bst` / `natbib` author-year. | UNCONFIRMED: the official Guide for Authors could not be fetched |
| Highlights, keywords, word/page limits, graphical abstract | Not retrieved | UNCONFIRMED |
| Generative-AI disclosure | Elsevier-wide policy asks for a declaration of generative-AI use before the References section; not confirmed for EAAI | UNCONFIRMED |

## Action items for the team

- Open the SI page and the Guide for Authors in a logged-in or normal browser. Confirm the deadline, the guest editors, the article-type string, the reference style (author-year vs numbered), and any highlights or word limits.
- Keep the BibTeX (`references/references.bib`) style-neutral. It works with both `elsarticle-num` and `elsarticle-harv`.

## Sources consulted

- https://www.sciencedirect.com/special-issue/337512/iot-in-disaster-management (403; content seen only through search snippets)
- https://www.myhuiban.com/journal/209 (aggregator listing for the EAAI SI: guest editors, dates, topics, article type)
- https://shop.elsevier.com/journals/engineering-applications-of-artificial-intelligence/0952-1976 (ISSN, IF, author requirements)
- https://d36wwddjd21ld7.cloudfront.net/s/engineering-applications-of-artificial-intelligence-citation-style/ (third-party citation-style guide, seen as a search result only)
