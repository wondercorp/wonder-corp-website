# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Wonder Corp marketing website — a single-page static site for a game studio based in San Francisco. The entire site lives in one file: `wondercorp.html` (~1,183 lines, ~516 KB).

## Architecture

**Single self-contained HTML file** with no build system, no external JS/CSS dependencies (aside from Google Fonts), and no package manager. All CSS is in a `<style>` block, all JS is in a `<script>` block at the bottom.

### Page Sections (in order)
1. **Nav** — Fixed top nav with scroll-triggered background change
2. **Hero** — Full-viewport intro with floating card suit animations
3. **About** — Company description with stat cards
4. **Quote Banner** — Decorative divider
5. **Products** — Game showcase (Veilfall featured with SVG phone mockup)
6. **Careers** — Job listings
7. **Contact** — Contact form and info
8. **Footer**

### Design System
- CSS custom properties defined in `:root` (purple/teal/gold palette with Wonderland theme)
- Typography: Playfair Display (headings), Crimson Pro (body), Space Mono (UI/labels)
- Animations: CSS keyframes for floating elements, JS IntersectionObserver for scroll fade-ins

## Development

No build step. Open `wondercorp.html` directly in a browser to preview. To serve locally:

```bash
npx serve .
# or
python -m http.server
```

## Working with This File

The HTML file is large (~516 KB) and exceeds typical read limits. Use offset/limit parameters or Grep to navigate to specific sections. CSS comment headers (e.g., `/* ═══ NAV ═══ */`) and HTML comment headers (e.g., `<!-- ═══ HERO ═══ -->`) delimit major sections.
