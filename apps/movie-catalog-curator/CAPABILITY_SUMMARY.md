# Movie Catalog Curator

- **Category:** Media Catalogs & Brand Websites
- **Replit Project:** `/@trentabecknell/Movie-Catalog-Curator`
- **Stack:** pnpm monorepo; Node.js 24/TypeScript 5.9; Express 5 API; PostgreSQL/Drizzle; Zod/OpenAPI/Orval-generated clients; React/Vite web frontend with TanStack Query, Wouter and Clerk; Expo/React Native mobile app; esbuild, Vitest and Node tests.
- **Clean Source Files:** 270

## Overview
A film catalog and discovery platform for browsing, searching, and streaming archival and public-domain titles, with a web client and companion Expo mobile app. It also supports member-owned catalogs and playlists, watch progress, submissions and rights-review workflows, an admin console, and developer-facing API access.

## Key Capabilities & Reusable Modules
- Film catalog and discovery APIs provide searchable, filterable, paginated asset browsing, metadata enrichment, scoring, and catalog administration.
- React web catalog delivers responsive discovery rails, title details, archival/direct video playback, audio controls, focus/remote navigation, and continue-watching experiences.
- Account-scoped collections, playlists, personal catalogs, and watch-progress features support saving titles and organizing household viewing.
- Private media vault and rights-management workflows include uploads/imports, playback mediation, submissions, review queues, licensing quotes, and asset rights/viewability checks.
- Public developer API includes API-key authentication/quota handling and OpenAPI-defined contracts, with generated Zod schemas and React query clients reusable across web and mobile.
- Companion Expo/React Native app reuses the generated API client and provides mobile catalog search, asset details, reusable cards, rights indicators, and audio playback.

## Source File Manifest
See [FILES_MANIFEST.json](FILES_MANIFEST.json) for the full list of 270 clean source and config files.
