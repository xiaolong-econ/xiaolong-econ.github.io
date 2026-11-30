# Xiaolong Hou — Academic website

A simple academic website with Times New Roman typography, a clear heading hierarchy, and restrained spacing. Built with plain HTML and CSS, with no installation or build step required.

Website: https://xiaolong-econ.github.io/

## Update the website

Edit a file on GitHub and commit the change to `main`:

- `index.html`: biography, affiliation, portrait, and contact information.
- `research.html`: publications, working papers, and work in progress.
- `teaching.html`: courses, evaluations, and awards.
- `teaching-portfolio.html`: course website links and selected teaching materials. Courses: Principles of Macroeconomics, Principles of Microeconomics, The Economics of Addiction, and Economics of Healthcare, arranged in a 2×2 grid (one column on phones). Economics of Healthcare is a planned course, not part of the teaching record. Preserve the existing teaching history. Use a small poetic opening, course names, and one brief description each; add website links when supplied. Keep typography restrained: 16px body text, roughly 18–20px section headings, and 18px poetic openings.
- `cv.html`: education and link to the full CV.
- `highlights.html`: Research Highlights, with a brief personal opening and three color-coded themes: Family, Children, and Education (teal); Culture, Norms, and Political Institutions (purple); and Addictive Behaviors (rust). Include only unpublished work and projects in progress. Keep new projects within their corresponding section, below the theme introduction. The page currently introduces interests only and contains no project entries, at Xiaolong’s request on 30 November 2026. Add project summaries only when supplied later. Preserve project IDs for direct links when projects are added.
- `images/highlights/`: existing local figures, not currently displayed on Research Highlights. The matrilineal figures are built in the research project (`Kinship_Conflict_GeoRDD/code/60_website_figures.py`, `61_website_maps_qgis.py` in QGIS, `62_website_publish.py`); re-run those rather than editing the PNGs.
- `style.css`: layout, colors, and typography.
- `photo.jpeg`: professional portrait.
- `CV.pdf`: full CV; replace this file to update the downloadable CV.

The CV and portrait are hosted directly in this repository. Course evaluations link to the existing Google Drive documents. Site content was migrated from https://sites.google.com/view/xiaolong-hou/home.

Publications are grouped under **Economics** and **Public Policy & Health**. Keep published author order and bold Xiaolong Hou's name. A short parenthesized note appears beside each group heading and wraps below when space is limited. At Xiaolong Hou's request on 9 October 2026, Economics displays **(All authors contributed equally)** without authorship symbols. In Public Policy & Health, **#** marks first author and **\*** marks corresponding author. Xiaolong Hou confirmed on 9 October 2026 that he is corresponding author on the PrEP paper (2026) and first author only on the medical-training paper (2025). For future papers, confirm roles from the publication or author before adding markers.

## Publish

In Settings → Pages, select **Deploy from a branch**, **main**, and **/(root)**. Changes to `main` then publish automatically. `.nojekyll` keeps the site as plain static files.

## Local preview

From the repository folder, run `python3 -m http.server 8000`, then open http://localhost:8000.
