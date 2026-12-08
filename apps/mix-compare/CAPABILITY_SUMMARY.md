# MixCompare

- **Category:** Music, Audio & B House Ecosystem
- **Replit Project:** `/@trentabecknell/MixCompare`
- **Stack:** TypeScript, React 18, Vite, Express, PostgreSQL (Neon) with Drizzle ORM, Tailwind CSS/shadcn UI, TanStack Query; Replit OIDC authentication and Google Cloud Storage audio uploads.
- **Clean Source Files:** 92

## Overview
AudioRevision is a web app for musicians and mixing engineers to organize song mixes into tracks with up to three revision rounds and compare them through A/B/C playback. It provides authenticated track management and uploads, synchronized audio playback with waveform seeking, and read-only share links for collaborators.

## Key Capabilities & Reusable Modules
- Track and revision management backed by PostgreSQL/Drizzle, with validated schema and per-user CRUD operations.
- Large audio file upload flow using upload sessions, progress reporting, and Google Cloud Storage object storage.
- A/B/C revision selection with synchronized playback position, quick switching, waveform visualization, seeking, volume controls, and keyboard shortcuts.
- Share-token-based read-only track access and audio streaming for external collaborators.
- Replit OIDC login with persisted sessions, canonical database user IDs, and authorization checks for stored audio objects.
- Reusable React UI primitives and app components for revision timelines, track headers, upload states, notifications, and responsive layouts.

## Source File Manifest
See [FILES_MANIFEST.json](FILES_MANIFEST.json) for the full list of 92 clean source and config files.
