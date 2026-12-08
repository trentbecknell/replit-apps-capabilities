# DonkeyWebGame

- **Category:** Games & Interactive Experiments
- **Replit Project:** `/@trentabecknell/DonkeyWebGame`
- **Stack:** TypeScript, React 18, Vite, Express, HTML5 Canvas 2D, Tailwind CSS/shadcn UI; Zustand state; Vitest/Testing Library; Drizzle ORM with Neon/PostgreSQL schema support.
- **Clean Source Files:** 85

## Overview
DonkeyOT is a browser-based 2D endless-runner game in which players guide an audio-engineer donkey through production-themed obstacles while collecting music-production items. The React Canvas game includes keyboard and touch controls, scoring and progression systems, responsive visuals, and audio; the Express backend currently provides development/static serving and placeholder API routes.

## Key Capabilities & Reusable Modules
- Canvas-based endless-runner engine with jump/double-jump physics, obstacle and collectible spawning, collision detection, and progressively increasing speed.
- Production-themed gameplay progression with weighted collectibles, power-ups, combos, score/high-score tracking, achievements, and session statistics.
- Desktop and mobile input support including keyboard, touch buttons, swipe gestures, orientation adaptation, and haptic feedback.
- Responsive game rendering and UI with parallax-style Cincinnati scenery, animated effects, overlays, and reusable shadcn/Radix components styled with Tailwind.
- Audio playback and game feedback effects, with browser-persisted high scores and an integrated music-player interface.
- TypeScript Express/Vite application scaffold with shared Drizzle/Zod user schema, abstract storage layer, and Vitest component-test setup.

## Source File Manifest
See [FILES_MANIFEST.json](FILES_MANIFEST.json) for the full list of 85 clean source and config files.
