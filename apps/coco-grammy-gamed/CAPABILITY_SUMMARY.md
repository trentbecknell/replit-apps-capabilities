# Coco Grammy Gamed

- **Category:** Games & Interactive Experiments
- **Replit Project:** `/@trentabecknell/Coco-Grammy-Gamed`
- **Stack:** TypeScript, React 18, Vite, Tailwind CSS, Express, Three.js via React Three Fiber/Drei, Zustand, Vitest; Drizzle ORM/Zod schema and in-memory user storage scaffold.
- **Clean Source Files:** 85

## Overview
A browser-based, Coco Jones Grammy-themed endless-runner game in which the player jumps over production-themed distractions and collects music-team members and power-ups. The interface tracks score and a browser-persisted high score, with game state, sound controls, and a Three.js scene; an alternate canvas-based game implementation is also present. The Express server primarily serves the Vite client, while its API routes and user-storage layer remain starter scaffolding.

## Key Capabilities & Reusable Modules
- Interactive runner-game mechanics with keyboard/mobile controls, collision handling, obstacles, collectibles, power-ups, scoring, combos, and achievements.
- Reusable React Three Fiber scene entities and environment modules for the player character, ground, obstacles, and musical-note collectibles.
- Zustand game-phase/score and audio stores, including music playback, mute handling, and hit/success sound effects.
- Game HUD and ready/playing/game-over flows, including high-score persistence in localStorage and restart controls.
- Express/Vite development and production client-serving setup with API route registration and request logging.
- Reusable Radix-based UI component library and shared Drizzle/Zod user schema with an in-memory CRUD storage adapter.

## Source File Manifest
See [FILES_MANIFEST.json](FILES_MANIFEST.json) for the full list of 85 clean source and config files.
