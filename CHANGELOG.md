# Changelog

All notable changes to this project will be documented in this file.

Format: [Date] - [Version] - [Type]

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
