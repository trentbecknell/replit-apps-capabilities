# Music Brief Matcher

- **Category:** Music, Audio & B House Ecosystem
- **Replit Project:** `/@trentabecknell/Music-Brief-Matcher`
- **Stack:** TypeScript/Node.js pnpm monorepo; Express 5 REST API, PostgreSQL with Drizzle ORM, OpenAPI with generated Zod and React Query clients; React 19/Vite web UI, Wouter, Tailwind CSS and Radix/shadcn components.
- **Clean Source Files:** 177

## Overview
Cue Desk is a music-supervision workspace for managing media briefs and a licensable music catalog, then surfacing candidate tracks for pitching and clearance. It provides a web dashboard for briefs, track metadata, CSV catalog imports, match pipeline stages, and curated external opportunity feeds, backed by a REST API and PostgreSQL.

## Key Capabilities & Reusable Modules
- Create, edit, browse, and monitor media briefs with deadlines, usage, territory, budget, mood, genre, and vocal requirements.
- Maintain a searchable music catalog with track metadata, ownership and rights status, availability windows, and bulk CSV import.
- Rank eligible tracks against briefs using mood/genre overlap, text keyword matching, vocal fit, availability, and one-stop clearance; retain rationale and match stages.
- Manage match lifecycle from suggestions through shortlist, pitch, interest, pass, and cleared, with dashboard counts and due-soon tracking.
- Aggregate and normalize external music licensing opportunities, track source/provenance status, and associate opportunities with possible catalog matches.
- Expose functionality through an OpenAPI-described Express API and shared generated Zod schemas and React Query client hooks.

## Source File Manifest
See [FILES_MANIFEST.json](FILES_MANIFEST.json) for the full list of 177 clean source and config files.
