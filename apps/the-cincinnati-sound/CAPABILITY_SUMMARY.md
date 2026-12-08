# The Cincinnati Sound

- **Category:** Music, Audio & B House Ecosystem
- **Replit Project:** `/@trentabecknell/The-Cincinnati-Sound`
- **Stack:** TypeScript pnpm workspace monorepo; React 19/Vite SPA with Wouter, TanStack Query and Tailwind; Express 5 API; PostgreSQL/Drizzle ORM; OpenAPI-generated Zod validation and React API client; YouTube/Spotify/Internet Archive/Library of Congress integrations.
- **Clean Source Files:** 150

## Overview
The Cincinnati Sound is a digital-museum web app for exploring Cincinnati music history, including an archive of people and recordings, associated places, and preservation sessions. Visitors can listen to and discover provider-hosted media, create local playlists, and submit community material for archival review; the backend exposes validated archive and media APIs backed by PostgreSQL.

## Key Capabilities & Reusable Modules
- Browse and search a structured music-history archive with featured records, statistics, detail pages, and related entries.
- Explore Cincinnati music locations and preservation sessions, and submit stories, artifacts, photos, or corrections for review.
- Search and import candidate media from YouTube, Spotify, Internet Archive, and Library of Congress with normalized provider metadata, source links, and rights/verification context.
- Persist and query media catalog records with provider search caching, freshness handling, request budgets, cooldowns, and safe failure warnings.
- Play media through source-hosted embeds using a persistent player and manage browser-local playlists.
- Share API contracts across server and client through OpenAPI-generated Zod schemas and React Query hooks; use reusable UI primitives, responsive layouts, and verified portrait/image-credit components.

## Source File Manifest
See [FILES_MANIFEST.json](FILES_MANIFEST.json) for the full list of 150 clean source and config files.
