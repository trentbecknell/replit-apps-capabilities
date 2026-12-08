# audomte

- **Category:** Music, Audio & B House Ecosystem
- **Replit Project:** `/@trentabecknell/audomte`
- **Stack:** Python 3, FastAPI, SQLite, Pydantic, Jinja2, Twilio SMS, SendGrid email; vanilla HTML/CSS/JavaScript PWA; Electron desktop app; C++ JUCE VST3/AU/AAX audio plugin; DAW export scripts; Docker, Railway/Render deployment, GitHub Actions.
- **Clean Source Files:** 115

## Overview
Audomte is a multi-part audio delivery and communications project for audio professionals, with a FastAPI web service for client/project management, paid file delivery, and email/SMS notifications. It also provides DAW integrations through a JUCE plugin, cross-platform Electron desktop watcher, and export scripts, alongside a browser-based PWA.

## Key Capabilities & Reusable Modules
- FastAPI and SQLite client, project, service, and delivery management, with typed request schemas and a server-rendered dashboard.
- Audio upload and customer delivery workflow with expiring tokenized links, download-count limits, payment confirmation/verification, and email/SMS notifications.
- Pluggable communications, payment-link, and phone-masking adapters for Twilio and SendGrid integrations and client privacy controls.
- Multi-platform DAW integrations: JUCE audio plugin, Electron watch-folder desktop app, and delivery scripts for Ableton, Logic Pro, Pro Tools, and Studio One.
- Responsive installable PWA with static assets, service-worker support, landing pages, and customer-facing delivery views.
- Build, installer, and deployment tooling for desktop/plugin releases and Railway/Render/Docker hosting, with GitHub Actions workflows.

## Source File Manifest
See [FILES_MANIFEST.json](FILES_MANIFEST.json) for the full list of 115 clean source and config files.
