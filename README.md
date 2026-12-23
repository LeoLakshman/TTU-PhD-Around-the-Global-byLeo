# TTU PhD Applicants 3D Globe Visualization

[![Live Demo](https://img.shields.io/badge/Live%203D%20Globe-Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)](https://ttu-phd-globe.onrender.com)
[![Globe.gl](https://img.shields.io/badge/3D%20Viz-Globe.gl-38BDF8?style=for-the-badge)](https://globe.gl/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](#)

An interactive 3D Earth visualization built with **Globe.gl**, **HTML/CSS**, and **JavaScript** that maps **Texas Tech University (TTU) Computer Science PhD applicants** by citizenship country, displaying applicant counts and detailed academic profiles (intended term, education history, GRE, and English proficiency) on click.

---

## Live Demo

- **Launch Interactive 3D Globe:** https://ttu-phd-globe.onrender.com

---

## Features

- **Interactive 3D Globe:** Renders night-time Earth imagery via `Globe.gl` with color-coded country markers (red for higher applicant counts, orange for smaller cohorts).
- **Country Navigation Sidebar:** Quickly jump to any country and inspect applicant counts.
- **Applicant Details Panel:** Click any country marker or sidebar item to view full applicant records (`Application ID`, `Intended Term`, `Education History`, `GRE Scores`, `English Proficiency`).

## Project Structure

```text
TTU-PhD-Around-the-Global-byLeo/
├── index.html             # Globe canvas, sidebar, and layout
├── script.js              # Data loading, aggregation, and Globe.gl rendering
├── details.html           # Applicant detail view
├── details.js             # Detail view rendering logic
├── PhD_Applications.json  # Applicant dataset
└── README.md
```

## Run Locally

```bash
python3 -m http.server 8000
# Open http://localhost:8000
```

---

<!-- repo-gardener:start -->
<sub>Automated hygiene check by **repo-gardener** · Last verified: 2026-12-23 06:23 UTC · Markdown docs audited: 1 · Checks passed: 5/5</sub>
<!-- repo-gardener:end -->
