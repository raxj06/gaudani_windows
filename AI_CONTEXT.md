# AI Context for Gaudani Windows

## Project Overview
- **Purpose**: A premium, high-aesthetic landing page for Gaudani Windows, specializing in custom aluminium/uPVC windows and facade systems.
- **Tech Stack**: HTML5, Vanilla CSS, Vanilla JavaScript, GSAP (GreenSock Animation Platform) for cinematic scrolling and animations.
- **Architecture**: Single-page application (SPA) architecture within a single `index.html` file, utilizing inline styling and scripting for performance and simplicity in this specific context.

## Current State
- **Version**: 0.2.0
- **Status**: Production Ready / Post-Merge
- **Last Updated**: 2026-04-26

## File Structure
```text
/
├── Gw_logo_green.png          # Primary brand logo
├── Gw_logo_transparent.png    # Transparent variant
├── index.html                 # Main application file (Structure, Style, Logic)
├── AI_CONTEXT.md              # Project context (This file)
└── CHANGELOG.md               # Change history
```

## Key Components
### Navigation
- **Location**: `index.html` (header)
- **Features**: Sticky behavior with blur effect, mobile-responsive hamburger menu.

### Animations & UI
- **Custom Cursor**: Dual-element cursor (dot + follower) with hover expansion.
- **Loader**: Branded entry sequence with progress bar.
- **Parallax**: Hero and showcase backgrounds utilize scroll-linked transformations.
- **Cinematic Scroll**: GSAP-powered 6-second smooth scroll for internal links.
- **Reveal System**: Intersection Observer-based entry animations for all sections.

## Design System
- **Colors**:
  - Green (Primary): `#0E523C`
  - Gold (Accent): `#C9A96E`
  - Off-white: `#F8F6F2`
- **Typography**:
  - Serif: `Cormorant Garamond` (Headings)
  - Sans: `DM Sans` (Body)
  - Mono: `DM Mono` (Accents/Stats)

## Known Issues
- All styles and scripts are inlined in `index.html`, which may become difficult to manage as the project grows.

## Future Improvements
- [ ] Externalize CSS and JS for better maintainability.
- [ ] Implement a backend or third-party service for the Inquiry form.
- [ ] Add more portfolio items with a lightbox feature.
