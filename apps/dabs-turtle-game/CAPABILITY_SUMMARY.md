# DABs Turtle Game

- **Category:** Games & Interactive Experiments
- **Replit Project:** `/@trentabecknell/DABs-Turtle-Game`
- **Stack:** TypeScript, React, Vite, Express, HTML Canvas 2D, Tailwind CSS, Zustand, PostgreSQL (pg/Drizzle), Vitest; Replit Connectors/Resend and Spotify embed integration.
- **Clean Source Files:** 86

## Overview
DAB’s Studio Run is a browser-based arcade runner where players guide DAB and turtle crew through a city, collecting allies and avoiding obstacles. The React Canvas game includes responsive keyboard/touch play, audio and a Spotify listening panel, local high scores, and a server-backed leaderboard with emailed score cards.

## Key Capabilities & Reusable Modules
- Canvas arcade game loop with procedurally drawn city scenery, character and van rendering, collisions, collectibles, obstacles, scoring, and progressive play mechanics.
- Responsive gameplay controls and UI supporting keyboard and touch input, adaptive canvas sizing, game phases, local high-score persistence, and audio toggling.
- Turtle crew follower and movement systems that provide reusable companion behavior and game-world animation.
- Leaderboard API with input validation, per-IP submission throttling, ranked score retrieval, PostgreSQL persistence, and public score projections.
- Personalized score-card email generation and delivery through Replit Connectors/Resend, with escaped user-provided HTML content.
- Modular React UI primitives and shared Drizzle/Zod data schemas, with Vitest and React Testing Library test infrastructure.

## Source File Manifest
See [FILES_MANIFEST.json](FILES_MANIFEST.json) for the full list of 86 clean source and config files.
