# Trent Engine

- **Category:** AI, Cognitive & Multi-Agent Engines
- **Replit Project:** `/@trentabecknell/Trent-Engine`
- **Stack:** pnpm monorepo; TypeScript/Node.js 24; React 19 + Vite; Express 5 API; PostgreSQL/Drizzle ORM; Clerk authentication; Zod/OpenAPI-generated clients; OpenAI integrations.
- **Clean Source Files:** 441

## Overview
Trent Engine is a private, evidence-grounded cognitive workspace that helps people reflect, understand their patterns, and consider possible responses while retaining control over their data and model. It combines guided thinking and AI-assisted reasoning with a visual thought map, sourced philosophical and wellbeing concepts, voice memos, and resource review workflows. The monorepo includes the web app, API, shared database/schema and generated API packages, plus a product-demo video app.

## Key Capabilities & Reusable Modules
- Evidence-based personal cognitive model: gathers user-approved reflection evidence, produces explainable insights and confidence, supports corrections while preserving append-only history, and provides Likely, Principled, and Aspirational self lenses.
- Guided thinking sessions: conducts staged reflection with questions, turn history and takeaways; includes voice input and spoken playback interfaces.
- Interactive thought-map workspace: captures and organizes thoughts, maps connections and positions, filters and inspects a visual board, and persists the workspace.
- Voice memo capture and processing: records, uploads, lists, revises transcripts, reviews AI-generated proposals, and accepts them into the workspace with configurable retention.
- Sourced concept library and resource governance: serves concepts across global, Asian-religion, Abrahamic, Western and psych/body domains; tracks source access and supports resource reports, review queues and triage.
- Reusable API and product-demo infrastructure: Express routes with Clerk auth and usage limits, PostgreSQL/Drizzle persistence, OpenAPI-derived Zod/React clients, plus a Vite/React narrated demo with reusable video scenes and playback controls.

## Source File Manifest
See [FILES_MANIFEST.json](FILES_MANIFEST.json) for the full list of 441 clean source and config files.
