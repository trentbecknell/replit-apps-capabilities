# Trading Desk

- **Category:** Trading, Markets & Civic / Career Operations
- **Replit Project:** `/@trentabecknell/Trading-Desk`
- **Stack:** TypeScript 5.9 pnpm monorepo; React/Vite with Wouter, TanStack Query, Clerk, and shadcn-style UI; Express 5 API; PostgreSQL with Drizzle ORM; Zod, OpenAPI/Orval-generated API clients and schemas; Plaid integrations.
- **Clean Source Files:** 287

## Overview
Trading Desk is an authenticated, paper-only trading and portfolio planning application for authoring rule-based plays, evaluating them against market context, and reviewing simulated recommendations and trades. It also supports goal-based trade and portfolio plans, historical/scenario analysis, and linking financial accounts through Plaid; brokerage execution is not implemented.

## Key Capabilities & Reusable Modules
- Author, version, publish, pause, duplicate, archive, and roll back rule-based paper trading plays with role-aware access controls.
- Evaluate play rules in sandbox or shadow modes, inspect match explanations and rule funnels, and run scenario or historical replay comparisons.
- Generate and review simulated trading recommendations with risk checks, approval/rejection decisions, automation policies, and paper-trade activity tracking.
- Manage financial goals and goal-linked paper trade or portfolio plans, including modeled contribution scenarios and portfolio allocation helpers.
- Connect, synchronize, and remove Plaid financial accounts; securely store encrypted access tokens and present balances, holdings, and transaction history.
- Provide a React trading desk UI backed by an Express API, shared PostgreSQL/Drizzle data models, and OpenAPI-generated TypeScript and Zod clients.

## Source File Manifest
See [FILES_MANIFEST.json](FILES_MANIFEST.json) for the full list of 287 clean source and config files.
