# Family Movie Catalog Curator

- **Category:** Media Catalogs & Brand Websites
- **Replit Project:** `/@trentabecknell/Family-Movie-Catalog-Curator`
- **Stack:** pnpm monorepo with TypeScript 5.9/Node.js; Express 5 API, PostgreSQL with Drizzle ORM, OpenAPI/Orval-generated Zod and React Query clients; React 19 + Vite web frontend, Expo/React Native mobile app, Clerk auth, OpenAI integration.
- **Clean Source Files:** 227

## Overview
A curated film and media catalog for discovering and browsing films, including archival and public-domain material, with web and mobile interfaces backed by a typed API. Users can manage personal catalogs, collections, household media, reviews, submissions, and watch progress; administrators have tools for importing, reviewing, and maintaining catalog assets.

## Key Capabilities & Reusable Modules
- OpenAPI-driven API contracts with generated Zod validators and React Query client hooks reusable across frontend and server packages.
- Film and media discovery, search, faceted browsing, pagination, provider metadata integrations, and reusable asset-card/rail UI patterns.
- Personal catalog, collection, household, watchlist, and watch-progress persistence backed by shared Drizzle/PostgreSQL schema.
- Archival media ingestion workflows including Archive.org imports, queued import jobs, sync history, catalog seeding, and source strategy tooling.
- Secure private media vault with upload reservations, remote imports, storage policies, authentication middleware, and SSRF protections.
- Rights-aware media operations including licensing quotes/fees, asset viewability and integrity checks, sensitive/adult-content review and scrubbing, and admin moderation tools.

## Source File Manifest
See [FILES_MANIFEST.json](FILES_MANIFEST.json) for the full list of 227 clean source and config files.
