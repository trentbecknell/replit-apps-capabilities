# TimbalandJudgeAudm8

- **Category:** Music, Audio & B House Ecosystem
- **Replit Project:** `/@trentabecknell/TimbalandJudgeAudm8`
- **Stack:** React 18 + TypeScript/Vite, Tailwind CSS, Wouter, TanStack Query; Express + Multer backend; Web Audio API analysis; OpenAI-compatible GPT-5 integration; Drizzle ORM/Neon dependencies.
- **Clean Source Files:** 78

## Overview
The Timbaland Oracle is a themed audio-mix review app where users upload a music file and receive technical mix measurements plus a creative AI verdict and star rating. Audio is decoded and analyzed in the browser, then the metrics are submitted to an Express endpoint for AI-generated feedback; the interface presents the results through visualizations and metric cards.

## Key Capabilities & Reusable Modules
- Accepts audio uploads through drag-and-drop or file picker, validates common audio types/extensions, and enforces a 50 MB server upload limit.
- Analyzes audio client-side with Web Audio API, calculating seven frequency-band values, RMS/loudness, peak and dynamic-range measurements, and stereo correlation/width when available.
- Provides an Express `/api/analyze` endpoint that receives uploaded audio and client metrics, calls an OpenAI-compatible GPT-5 service, and returns normalized verdict/rating data; includes a health endpoint.
- Visualizes submitted audio with a canvas waveform and seven-band frequency bars, alongside loudness, dynamic range, peak, and optional stereo-width metric cards.
- Renders AI feedback as a themed oracle verdict with categorical rating, star display, and a retry flow for analyzing another mix.
- Provides shared Zod analysis-result validation/types and reusable React UI primitives, query-client wiring, and toast notifications.

## Source File Manifest
See [FILES_MANIFEST.json](FILES_MANIFEST.json) for the full list of 78 clean source and config files.
