# Destiny Artist Admin

- **Category:** Music, Audio & B House Ecosystem
- **Replit Project:** `/@trentabecknell/Destiny-Artist-Admin`
- **Stack:** TypeScript pnpm monorepo: React 19/Vite frontend, Express 5 API, PostgreSQL with Drizzle ORM, Clerk authentication, Zod/Orval OpenAPI-generated API clients; TanStack Query.
- **Clean Source Files:** 181

## Overview
Destiny Artist HQ is a private shared business and creative workspace for an artist and their team, with a public landing page and authenticated access. It coordinates song production, launch tasks and roadmap milestones, goals/results, team membership and Samply audio references through a React app and API backed by PostgreSQL.

## Key Capabilities & Reusable Modules
- Shared task planning with workstream lanes, statuses, assignments, optional dates, milestone links, and scheduling/risk helpers.
- Song inventory and production pipeline tracking across creative stages, with Samply project/audio browsing and selected audio reference imports.
- Quarterly and annual goal management with target ranges and dated actual snapshots for progress assessment.
- Strategic roadmap milestones with editable planning status, workstream/focus metadata, target dates, and linked task progress.
- Team workspace onboarding with Clerk-authenticated membership, discipline profiles, expiring single-use invitations, and invite-session support.
- Reusable API contract/tooling: OpenAPI spec generates typed React Query hooks and Zod schemas; shared Drizzle schema models workspace records.

## Source File Manifest
See [FILES_MANIFEST.json](FILES_MANIFEST.json) for the full list of 181 clean source and config files.
