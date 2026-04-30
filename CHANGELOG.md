# Changelog

All notable changes to this project will be documented in this file.

Format: [Date] - [Version] - [Type]

---

## [0.3.0] - 2026-04-30

### Added
- Integrated **Instagram and LinkedIn** social media links in the footer for enhanced brand connectivity.
- Custom **SVG icons** for social platforms with smooth, cinematic hover animations.
- Gold accent styling (`var(--gold)`) on social icon hover to maintain brand consistency.

### Technical Details
- Added `.footer-social` and `.social-icon` CSS blocks to the inlined style section.
- Embedded optimized SVG paths directly in `index.html` for zero-latency icon rendering.
- Implemented `target="_blank"` and `rel="noopener noreferrer"` for secure external linking.

---


## [0.2.0] - 2026-04-26

### Added
- Integrated **n8n Webhook** for functional inquiry form submissions with validation (from `main`).
- Re-implemented the **Global Scroll Handler** and **Hero Reset** logic (from `raj`) to ensure animations feel fresh every time the user returns to the top.
- Improved navigation visibility by dynamically switching link and hamburger menu colors between white (over green background) and black (over white background).
- Adjusted navigation link font size to **13px** for better readability and brand alignment.
- Integrated **SEO Meta Tags** and **JSON-LD Structured Data** for local business ranking.
- Added **Favicon** using the brand logo.

### Fixed
- Resolved a critical JavaScript syntax error introduced during the branch merge that caused the site to get stuck on the loading screen.
- Resolved `z-index` conflict between navigation bar and mobile menu close button.
- Optimized smooth scroll duration (1.5s) and easing (`power2.out`) for an instant yet cinematic response.
- Fixed logo text alignment and rounded logo corners for consistent branding.

### Technical Details
- Merged feature sets from both `main` and `raj` branches.
- Standardized form input `name` attributes for reliable data extraction.
- Optimized performance by removing conflicting `scroll-behavior: smooth` CSS.

---

## [0.1.0] - 2026-04-26

### Added
- Project initialization and analysis.
- Created `AI_CONTEXT.md` and `CHANGELOG.md`.

### Changed
- Rounded logo corners across the site (Nav, Loader, Footer) using `border-radius: var(--radius-lg)` for a more modern, polished look.
- Improved logo typography alignment by setting `align-items: flex-start` and adding a `4px` optical margin to "WINDOWS" to ensure it aligns perfectly under the "G" of "Gaudani".
- Optimized internal link smooth scroll by removing conflicting CSS `scroll-behavior: smooth`, reducing duration to `1.5s`, and switching to `power2.out` easing to eliminate the "pause" delay.
- Implemented functional portfolio filtering with smooth scale and fade transitions.
- Implemented comprehensive on-page SEO (Meta tags, Open Graph, Twitter cards, and JSON-LD Structured Data).
- Added site favicon using the brand logo.
- Fixed mobile menu close button clickability by adjusting `z-index` layers.

### Technical Details
- Analyzed `index.html` structure (2390 lines).
- Identified GSAP-powered cinematic scroll and custom cursor logic.
- Verified asset links for brand logos and portfolio images.

### Design Decisions
- Maintain single-file structure for `index.html` to keep the deployment simple for a landing page, while acknowledging the need for externalization in future growth.
