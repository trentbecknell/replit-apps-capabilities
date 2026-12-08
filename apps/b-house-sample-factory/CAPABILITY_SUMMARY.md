# B House Sample Factory

- **Category:** Music, Audio & B House Ecosystem
- **Replit Project:** `/@trentabecknell/B-House-Sample-Factory`
- **Stack:** pnpm TypeScript monorepo; React 19/Vite frontend with TanStack Query, Wouter, Clerk, Tailwind/shadcn; Express 5 API; PostgreSQL/Drizzle; OpenAPI-generated Orval React Query and Zod clients; private Google Cloud Storage uploads; OpenAI title generation and audio metadata tooling.
- **Clean Source Files:** 165

## Overview
B House Sample Factory is a private workspace for cataloging original audio recordings, retaining their source filenames and storage lineage, and preparing approved commercial titles. Users can upload and manage recordings and stems, inspect factual audio metadata, connect REAPER workflows, generate title candidates, and export their catalog.

## Key Capabilities & Reusable Modules
- Authenticated, user-scoped catalog with search, dashboard counts, editable metadata, rights and analysis statuses, and CSV export.
- Direct-to-private-storage resumable audio upload with session recovery, ZIP batch import, and original provenance retention.
- Audio playback and waveform visualization plus metadata extraction/evidence for technical properties and embedded BPM/key tags without inventing missing values.
- AI-assisted generation of five commercial title candidates with explicit approval kept separate from original titles.
- Private stem management and REAPER integration with per-track device pairing, scoped credentials, resumable stem upload, hash verification, and safe receipts.
- OpenAPI-driven API contracts with generated TypeScript client hooks and Zod schemas shared across workspace packages.

## Source File Manifest
See [FILES_MANIFEST.json](FILES_MANIFEST.json) for the full list of 165 clean source and config files.
