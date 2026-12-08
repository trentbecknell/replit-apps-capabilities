# Market Organism

- **Category:** Trading, Markets & Civic / Career Operations
- **Replit Project:** `/@trentabecknell/Market-Organism`
- **Stack:** pnpm monorepo with Node.js 24 and TypeScript 5.9; React/Vite frontend; Express 5 API; PostgreSQL/Drizzle package; Zod validation and OpenAPI-driven Orval generated clients/schemas.
- **Clean Source Files:** 133

## Overview
Market Organism provides a regional market overview for North America, Europe, Asia Pacific, and emerging markets using daily market data from multiple providers. It visualizes available index or explicitly labeled ETF-proxy histories, compares changes only across shared trading dates, and communicates provider status and data limitations.

## Key Capabilities & Reusable Modules
- Aggregates market data from Alpha Vantage, Massive, Twelve Data, and STOXX, with provider-specific instrument mappings and explicit index-versus-ETF proxy labeling.
- Exposes health and market-index endpoints with OpenAPI contracts, generated TypeScript API clients, and Zod request/response validation.
- Fetches and normalizes daily histories into snapshots with latest/previous closes, daily percentage change, and bounded historical points.
- Caches provider responses, coalesces in-flight requests, applies retry pauses for provider failures/rate limits, and returns stale data with status messaging when possible.
- Builds a four-region overview from multiple sources and ranks available exact indexes ahead of proxies while keeping supplemental Massive benchmarks distinct.
- Plots rebased regional price changes on shared dates only, omitting incomplete histories rather than filling missing values; includes source ledger, refresh/status UI, and disclosures.

## Source File Manifest
See [FILES_MANIFEST.json](FILES_MANIFEST.json) for the full list of 133 clean source and config files.
