# ORBIT — Project Steering

## What this project is
ORBIT: Haunted Fleet Control Room is a spooky 2.5D "planet office" that turns a scattered fleet of AI agents (Muse, Grok, Doubao and more) into one living star map. It was built for the Kiroween 2026 hackathon, Frankenstein category: unrelated tools and agent systems stitched into one coherent application.

## Hard boundaries (never violate)
- The public DEMO is fully fictional and offline. Every seat, planet, status and story beat is invented DEMO data. It is NOT real-time monitoring and must never be described as live data.
- The DEMO is a single self-contained HTML file: vanilla HTML/CSS/JavaScript, zero runtime dependencies, zero build dependencies, no backend, no database, no environment variables, no tokens, no network requests.
- Interactions (click, search, playing the story) only change what the page shows. Nothing is ever written back to any real system.
- Internal history data, real snapshots and development scripts are never published. Only the public dist (index.html + manifest.json) is public.

## Conventions
- Bilingual README (Chinese + English) with identical claims in both halves.
- The 60-second story must support play / pause / reset, loop only as an explicit option, and auto-pause when the page is hidden.
- Mobile gets a bottom drawer for seat details; desktop gets a side panel.
- Any new claim in docs must be verifiable from the shipped file itself.
