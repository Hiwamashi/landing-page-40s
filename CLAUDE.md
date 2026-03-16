# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Retro-themed (80s/90s neon) landing page for a 40th birthday party invitation. Single-page React app with countdown timer, event details, and RSVP section. All content is in German.

## Commands

- `npm run dev` — Start Vite dev server
- `npm run build` — Production build
- `npm run preview` — Preview production build locally

## Architecture

**Monolithic single-page app** — nearly all UI lives in `src/LandingPage.jsx` (~640 lines):

- **Color palette** (`const C`) — centralized neon color tokens used throughout
- **Global CSS** — injected via template literal (`<style>{globalCSS}</style>`), includes Google Fonts imports and keyframe animations
- **Helper components** — `Stars`, `ScanLines`, `NeonDivider`, `SectionLabel`, `AnimatedSection` (all defined in same file)
- **Custom hook** — `useInView()` wraps IntersectionObserver for scroll-triggered entrance animations
- **Countdown component** — real-time timer targeting April 18, 2026 19:00:00

Entry point: `src/main.jsx` → renders `<LandingPage />` into `#root`.

## Styling Approach

100% inline React styles + global CSS via template literal. No CSS files, no Tailwind, no component library. Retro neon aesthetic with extensive CSS keyframe animations (flicker, glow, grid-scroll, star-twinkle, etc.).

## Tech Stack

React 19 + Vite 6. Plain JavaScript (no TypeScript). No router, no state management library, no testing framework.

## Deployment

Built for Coolify deployment. The `dist/` directory contains the production build output.
