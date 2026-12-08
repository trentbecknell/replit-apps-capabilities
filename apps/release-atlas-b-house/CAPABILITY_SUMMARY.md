# Release Atlas — The B House

- **Category:** Music, Audio & B House Ecosystem
- **Replit Project:** `/@trentabecknell/Release-Atlas-The-B-House`
- **Stack:** TypeScript/Node.js pnpm workspace monorepo: Express 5 API, React + Vite frontend, Drizzle ORM, PostgreSQL schema/migrations, OpenAPI/Orval and generated Zod/API client, Clerk authentication, TanStack Query, Tailwind CSS/shadcn-Radix UI; Google Cloud Storage integration.
- **Clean Source Files:** 294

## Overview
Release Atlas is a read-only music-market intelligence application that aggregates observed release schedules, release metadata, geographic evidence, publisher schedules and market signals into a browsable analytics dashboard. Users can explore release activity and coverage over time and across regions, examine schedule and label/imprint outlooks, and inspect source/evidence quality; its stated product direction emphasizes evidence-backed supply-and-demand insights rather than catalog management.

## Key Capabilities & Reusable Modules
- Collects, parses, persists and refreshes external label, editorial, and publisher release schedules, tracking dates, source status, changes and future schedule horizons.
- Ingests release metadata and geographic evidence, including label ownership and location signals, with adapters, gap profiling, refresh transitions and coverage reporting.
- Provides schedule analytics and regional aggregation APIs for release counts, genre/grouping breakdowns, geographic outlooks, maps, heatmaps and source reach.
- Models market observations and signal sources and exposes market-signal/release-intelligence endpoints alongside release-listener observations and summaries.
- Ships a React analytics interface with dashboard, activity, coverage, regional exploration, listener views, schedule visualizations and evidence/source context.
- Defines reusable PostgreSQL/Drizzle schemas, OpenAPI contracts, generated Zod schemas/types and a React API client shared across workspace packages.

## Source File Manifest
See [FILES_MANIFEST.json](FILES_MANIFEST.json) for the full list of 294 clean source and config files.
