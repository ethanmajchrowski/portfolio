Project Overview

This is a static personal engineering portfolio hosted on GitHub Pages. It showcases 3–4 flagship mechanical and aerospace engineering projects alongside smaller builds, featuring interactive 3D CAD models, simulation/test plots, and short videos.

**Tech Stack & Constraints**
- Languages: Plain semantic HTML5, modern CSS3 (custom properties, Flexbox, Grid), and vanilla ES6+ JavaScript.
- Zero Build Tools: Do NOT introduce React, Vue, Tailwind, TypeScript, Node.js, npm, webpack, Vite, or any bundler/transpiler.
- External Libraries: Only load lightweight browser libraries via official CDN `<script>` tags when explicitly requested (e.g., @google/model-viewer for 3D .glb models, Plotly.js or Chart.js for interactive plots).
- GitHub Pages Compatibility: Use strictly relative file paths (./assets/... from index.html and ../assets/... from projects/*.html). Never use root-leading / paths, which break when hosted under subpaths.

Directory Structure
- /index.html — Main landing page (Name, Introduction section, spotlight project, smaller project grid, contact information)
- /projects/ — Individual deep-dive project case study pages.
- /css/style.css — Single shared stylesheet using CSS custom properties for colors, spacing, and typography.
Incomplete/placeholder:
- /js/main.js — Currently empty file. If needed, JS functionality will go here.
- /assets/models/ — Binary glTF (.glb) 3D CAD files.
- /assets/media/ — Compressed .mp4 video loops and .webp/.png images.
- /assets/plots/ — Will contain plot data from testing.

Coding & Editing Workflow

- Keep HTML clean, accessible (proper alt text, semantic headings, <main>, <section>, <nav>), and responsive across desktop and mobile viewports.
- Reuse existing CSS variables and utility classes in css/style.css before creating new styles.
- Make minimal, targeted edits when asked to update a specific section—do not refactor unrelated files unless requested.