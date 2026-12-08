# AudioSepWeb

- **Category:** Music, Audio & B House Ecosystem
- **Replit Project:** `/@trentabecknell/AudioSepWeb`
- **Stack:** TypeScript/React 18 frontend (Vite, Tailwind CSS, shadcn/ui, TanStack Query); Node.js/Express API with Drizzle ORM and PostgreSQL-compatible Neon/object storage; Python audio-processing/GPU workers via Modal and Replicate; Vitest tests.
- **Clean Source Files:** 119

## Overview
AudioSepWeb is a web app for separating uploaded audio tracks into vocals, drums, bass, and other stems, with preview/studio processing paths. It orchestrates GPU jobs through Modal or Replicate, stores resulting audio in object storage or filesystem fallbacks, and provides playback, streaming, and downloads through a React interface.

## Key Capabilities & Reusable Modules
- Upload audio via server multipart endpoint or presigned object-storage URL, with file validation and large-upload support.
- Submit and track asynchronous preview/studio stem-separation jobs using Modal and Replicate provider abstraction, provider selection, retries, recovery, and failover.
- Separate audio into vocals, drums, bass, and other stems with Python/GPU worker processing and optional quality verification.
- Persist job metadata and stem locations; manage uploads and outputs across object storage and filesystem fallback paths.
- Stream stems for in-app playback and download individual stems, with selectable quality and legacy path compatibility.
- Provide a React upload/processing/results interface with audio controls, troubleshooting/help content, and responsive reusable UI components.

## Source File Manifest
See [FILES_MANIFEST.json](FILES_MANIFEST.json) for the full list of 119 clean source and config files.
