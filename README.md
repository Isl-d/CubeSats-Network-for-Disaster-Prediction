# CubeSats Network for Disaster Prediction

Journal paper in preparation for the Elsevier special issue
[IoT in Disaster Management](https://www.sciencedirect.com/special-issue/337512/iot-in-disaster-management)
in *Engineering Applications of Artificial Intelligence* (submission window reportedly 1 Oct 2026 – 15 Jun 2027; confirm on the official page).
"CubeSats Network for Disaster Prediction" is listed verbatim as one of the special issue's topics.

**Idea:** a networked CubeSat constellation that detects and *predicts* disasters (floods, wildfires, tropical cyclones, landslides) with onboard ML, learns collaboratively through federated learning over inter-satellite links, fuses ground IoT sensor data, and downlinks compact alerts instead of raw imagery.

## Repository layout

| Path | Contents |
|---|---|
| `paper/` | LaTeX source (Elsevier `elsarticle`). Main file: `paper/main.tex`, one file per section in `paper/sections/`. |
| `references/references.bib` | Verified bibliography used by the paper. |
| `references/LITERATURE.md` | Annotated reading list grouped by topic. |
| `references/VERIFICATION.md` | Link/DOI verification report. |
| `datasets/DATASETS.md` | Survey of public datasets with access links and recommended core set. |
| `docs/special_issue.md` | Target venue: scope, dates, author rules, and what is still unconfirmed. |
| `docs/initial_notes.txt` | Text of the initial notes. |

## Building the paper

**Overleaf (easiest for co-authors):** New Project → Import from GitHub → this repo; set main document to `paper/main.tex`.

**Locally:**
```bash
cd paper && latexmk main.tex      # TeX Live / MacTeX
# or
cd paper && mkdir -p build && tectonic main.tex --outdir build   # lightweight alternative
```
