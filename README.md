# stat230project6

Data science portfolio site for STAT 230 (BYU), Unit 6 project, hosted on GitHub Pages.

- `index.html` – portfolio landing page (Home / Projects / About)
- `all_trails_analysis.qmd` – Quarto source for *Hiking Trail Analysis*, an ANCOVA on National Park trail ratings
- `all_trails_analysis.html` – rendered, self-contained report (`embed-resources: true`)
- `all_trails.json` – the AllTrails National Parks dataset

Render with `quarto render all_trails_analysis.qmd` (needs tidyverse, jsonlite, emmeans, car, broom, gridExtra, knitr).
