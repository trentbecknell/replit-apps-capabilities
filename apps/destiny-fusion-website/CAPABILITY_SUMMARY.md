# Destiny Fusion Website

- **Category:** Media Catalogs & Brand Websites
- **Replit Project:** `/@trentabecknell/Destiny-Fusion-Website`
- **Stack:** pnpm monorepo; TypeScript; React 19, Vite, Wouter, Tailwind CSS 4, Radix UI and Framer Motion; Express 5 API; PostgreSQL with Drizzle ORM; OpenAPI, Orval-generated Zod schemas and React Query client.
- **Clean Source Files:** 145

## Overview
A monorepo hosts the Queen Destiny artist website alongside an Express API and shared database/API-contract packages. The site presents the artist's music, shows, story, videos, press materials and contact/signup experience, with subscriber emails stored through the API.

## Key Capabilities & Reusable Modules
- Multi-page artist site with routes for home, music, live shows, watch, story, electronic press kit and contact/connect.
- Composable landing-page sections and reusable layout elements, including navigation, footer, transitions, botanical visuals and soundtrack player.
- Structured artist content modules for releases, tour dates, videos, press, photos, influences and social moments, with show-date and gallery helpers.
- Email subscription API with Zod-backed validation, lowercased email deduplication, persistence and user-facing result messages.
- PostgreSQL subscriber storage modeled and accessed with Drizzle ORM and generated insert validation schemas.
- Shared OpenAPI specification with generated Zod API types and React API client/hooks, plus health-check endpoint and request logging.

## Source File Manifest
See [FILES_MANIFEST.json](FILES_MANIFEST.json) for the full list of 145 clean source and config files.
