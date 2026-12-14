<p align="center">
  <img src="assets/nexus-banner.svg" alt="Animated NEXUS Intelligence banner" width="100%">
</p>

# NEXUS Intelligence

> **[🚀 OPEN THE LIVE APPLICATION → https://ruhioki.github.io/NEXUS-Intelligence/](https://ruhioki.github.io/NEXUS-Intelligence/)**

**See the signal. Know what comes next.**

NEXUS Intelligence is a premium, browser-based financial data exploration project. It combines cinematic, scroll-driven product storytelling with a working analytics workspace for exploring revenue, cost, estimated profit, units, and category-level performance.

## Launch experience

The launch-upgrade branch adds a richer scroll-led experience while preserving the existing static HTML/CSS/JavaScript architecture and the `#workspace` analytics workflow.

- **Cinematic story sequence:** Four capability chapters with an accompanying visual state that responds as each chapter enters view.
- **Kinetic manifesto:** Scroll-linked emphasis for the project's core principles, with a simpler observer-based fallback.
- **Smooth anchor navigation:** Lenis enhancement on larger, non-reduced-motion viewports; native browser scrolling remains the fallback if the CDN is unavailable.
- **Scroll choreography:** GSAP and ScrollTrigger are loaded progressively for chapter activation, manifesto motion, and refresh after page resources settle.
- **Tactile details:** Cursor spotlight borders, restrained hero tilt, subtle pointer glow, refined controls, and a scroll-progress indicator.
- **Responsive and reduced-motion guardrails:** Mobile uses native scrolling, and reduced-motion preferences disable the heavier motion layer.

The external animation libraries are progressive enhancements. The core CSV analysis and workspace do not depend on them.

## Highlights

- **Cinematic experience:** Animated hero visualization, scroll reveals, ambient motion, responsive layouts, and a premium dark-first design.
- **Interactive analysis:** Revenue and estimated profit summaries, margin calculations, category filters, trend visualization, searchable records, and sortable tables.
- **Bring your own data:** Import CSV files directly in the browser.
- **Data quality checks:** Detect missing cells and exact duplicate rows.
- **Automated observations:** Generate simple descriptive notes from the currently filtered dataset.
- **Export:** Download the current dataset as a CSV file.
- **Theme toggle:** Switch between dark and light presentation.
- **Accessibility:** Semantic controls, accessible labels, and reduced-motion support.
- **Privacy-conscious processing:** CSV parsing and analysis run locally in the browser. The app does not upload your dataset to a server.

## Try it

1. Open the [live application](https://ruhioki.github.io/NEXUS-Intelligence/).
2. Explore the included illustrative retail-performance dataset.
3. Filter by category, change sorting, search the records, and inspect the chart and generated observations.
4. Choose **Import CSV** to analyze your own data.
5. Export your data when finished.

For the best results with a custom CSV, include columns with recognizable names such as `date`, `category`, `revenue` or `sales`, `cost`, `units`, and `orders`. The app uses column-name matching for its summary metrics; unfamiliar schemas may need their headers renamed first.

## Run locally

Clone or download the repository and open `index.html` in a modern browser. No package manager, build step, or API key is required.

## Deployment

GitHub Actions deploys the static site to GitHub Pages on every push to `main`.

1. Open **Settings → Pages** in the repository.
2. Select **GitHub Actions** as the build and deployment source.
3. Check the **Actions** tab for deployment status.

## Technology

- HTML5, CSS, and vanilla JavaScript
- Canvas-based data visualizations
- Animated SVG
- GitHub Actions and GitHub Pages

## Important note

This is an educational analytics project. Included financial figures are illustrative, descriptive metrics depend on the imported data, and outputs are not investment recommendations or forecasts.

## Source

[View the repository on GitHub](https://github.com/ruhioki/NEXUS-Intelligence)

---

Built as a real-world data project with an emphasis on design, usability, and transparent analysis.
