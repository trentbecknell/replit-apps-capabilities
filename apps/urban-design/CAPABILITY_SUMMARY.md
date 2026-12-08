# Urban Design

- **Category:** Trading, Markets & Civic / Career Operations
- **Replit Project:** `/@trentabecknell/Urban-Design`
- **Stack:** pnpm workspaces monorepo; TypeScript 5.9; React 19, Vite, Wouter, TanStack Query, Tailwind CSS and shadcn/ui; Express 5 API; OpenAPI with Orval-generated React Query client and Zod schemas; PostgreSQL/Drizzle setup; Resend email and Twilio voice integrations.
- **Clean Source Files:** 125

## Overview
A personal portfolio and capability showcase for Becknell Studio presents professional background, project work, products, ideas, and categorized capabilities. Its companion Express API provides health checks, contact form email delivery with submitter confirmation, and a Twilio-powered call-bridging endpoint; shared packages define API contracts and client/schema generation, while the database schema is currently only a scaffold.

## Key Capabilities & Reusable Modules
- Portfolio pages for home, about, work/project details, products, ideas, people, career timeline, resume, capabilities, and contact.
- Structured portfolio content models for capability groups, projects, career history, and experience, including relationships between capabilities and projects.
- Contact endpoint validates required fields, emails the portfolio owner through Resend, and attempts a confirmation email to the submitter.
- Voice-call endpoint initiates a Twilio call to a visitor and serves a TwiML webhook to connect the call to the configured destination.
- OpenAPI contract with Orval generation for a typed React Query API client and Zod API schemas.
- Reusable React UI component library and app layout/navigation, with responsive and toast hooks/utilities.

## Source File Manifest
See [FILES_MANIFEST.json](FILES_MANIFEST.json) for the full list of 125 clean source and config files.
