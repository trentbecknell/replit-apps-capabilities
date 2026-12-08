# Meeting Cost Timer

- **Category:** Trading, Markets & Civic / Career Operations
- **Replit Project:** `/@trentabecknell/Meeting-Cost-Timer`
- **Stack:** TypeScript pnpm monorepo: React 19 + Vite frontend with Tailwind CSS, TanStack Query, and Radix/shadcn-style UI; Express API; OpenAPI 3.1-generated React Query client and Zod schemas; Drizzle ORM workspace library.
- **Clean Source Files:** 120

## Overview
Meeting Cost Timer lets users configure attendee count, meeting length, and salary, then visualize the live labor cost of a meeting. It supports occupation-based wage lookup using bundled BLS OES data as well as manual salary presets, with a separate Express API serving health and salary lookup endpoints.

## Key Capabilities & Reusable Modules
- Interactive meeting setup with bounded attendee controls, preset/custom durations, and projected budget and per-minute burn-rate calculations.
- Debounced job-title salary search against BLS OES occupation data, returning median and percentile wages through a typed API.
- Manual salary selection and fallback, allowing meeting-cost estimates without a successful occupation lookup.
- Live meeting cost timer with configurable inputs and a reset flow back to setup.
- OpenAPI-driven API contracts with generated React Query hooks/client and reusable Zod validation schemas for health, salary results, parameters, and errors.
- Reusable accessible UI primitives, responsive/mobile hooks, toast notifications, animation, and error-boundary support in the frontend.

## Source File Manifest
See [FILES_MANIFEST.json](FILES_MANIFEST.json) for the full list of 120 clean source and config files.
