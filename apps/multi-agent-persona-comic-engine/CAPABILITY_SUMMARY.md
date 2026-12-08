# Multi-Agent Persona Comic Engine

- **Category:** AI, Cognitive & Multi-Agent Engines
- **Replit Project:** `/@trentabecknell/Multi-Agent-Persona-Comic-Engine`
- **Stack:** pnpm TypeScript monorepo; React, Vite, Wouter, TanStack Query, Tailwind/shadcn-style UI; Express 5 API; PostgreSQL with Drizzle ORM; Zod, OpenAPI/Orval-generated contracts and React hooks; Replit-managed OpenAI integration for text and image generation.
- **Clean Source Files:** 153

## Overview
A persistent character-simulation app autonomously generates scenes between recurring personas, records their memories and relationship changes, and edits the results into serialized comic strips. Users can browse comics and world/storyline state, inspect and update character profiles, generate panel artwork, and review behind-the-scenes scene decisions.

## Key Capabilities & Reusable Modules
- Multi-stage AI scene orchestration: a director sets circumstances and private goals, autonomous characters take turns, and an evaluator decides when a scene ends.
- Persistent simulation state: PostgreSQL/Drizzle stores world events, character personas and memories, relationship metrics, scene transcripts, story threads, and comic issues.
- Consequence analysis and continuity: scene aftermath updates character moods, memories, relationships, and active/resolved story threads for future generations.
- Comic editing and illustration pipeline: selects 3–6 panels grounded in scene dialogue, generates consistent panel images from character references, stores artwork, and supports resuming incomplete illustration.
- Typed API and reusable client contracts: OpenAPI definitions generate Zod schemas and React Query hooks; Express routes expose dashboards, world/character/storyline/comic browsing, persona edits, scene generation, illustration, and scene-inspection endpoints.
- React comic-oriented interface for dashboard, comic archive/reader, character roster/profile, world state, storylines, and behind-the-scenes scene inspection.

## Source File Manifest
See [FILES_MANIFEST.json](FILES_MANIFEST.json) for the full list of 153 clean source and config files.
