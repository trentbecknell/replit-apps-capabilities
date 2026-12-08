# Job Scout

- **Category:** Trading, Markets & Civic / Career Operations
- **Replit Project:** `/@trentabecknell/Job-Scout`
- **Stack:** pnpm TypeScript monorepo; Express 5 API, PostgreSQL/Drizzle ORM, Zod and OpenAPI/Orval-generated API types/client, React/Vite/Tailwind web frontend, Expo/React Native mobile app, Clerk authentication, OpenAI integration modules.
- **Clean Source Files:** 348

## Overview
Vertical Headhunter is a cross-platform career-search workspace that helps a candidate discover and evaluate job opportunities, manage their career profile, and track applications through a pipeline. It combines a React web experience and Expo mobile app with an authenticated Express API, AI-assisted job/company intelligence and sourcing, and a browser extension designed to support guarded application submission.

## Key Capabilities & Reusable Modules
- Candidate profile and onboarding flows capture work history, capabilities, career preferences, and resume-related information, with shared Drizzle schemas and generated validation/API types.
- Opportunity discovery provides a feed, search/filtering and detailed job views, fit scoring/rescoring, career-value and gap analysis, and market insights.
- Application and pipeline management supports tracking stages, application questions and answers, event history, and prepared/confirmed submission workflows with a browser-extension handoff and safety/privacy guardrails.
- AI-enabled career assistance includes a conversational agent, resume/profile parsing and enrichment, opportunity thesis generation, sourcing, and company intelligence with signals, hypotheses, and scoring.
- Reusable API platform exposes authenticated Express routes backed by PostgreSQL/Drizzle and an OpenAPI contract, with generated React Query client and Zod schema packages shared across web and mobile.
- Cross-platform and integration modules include an Expo mobile client, reusable React audio recording/playback/streaming hooks, and server-side OpenAI audio, image, and batch clients.

## Source File Manifest
See [FILES_MANIFEST.json](FILES_MANIFEST.json) for the full list of 348 clean source and config files.
