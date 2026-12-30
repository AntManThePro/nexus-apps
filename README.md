# NEXUS Apps — live site

One repo, one Netlify site, five standalone pages built from the cleaned
Playground files in workspace/your_files/nexus-playground-clean/.

- index.html — hub linking to all five
- data-stream.html — NEXUS Cognitive (React-only)
- truly-unruly.html — Truly Unruly (Tailwind)
- artwork.html — NEXUS Artwork (Tailwind)
- latency-simulator.html — Latency Cascade Simulator (React-only)
- architect.html — NEXUS Architect (React-only)

Each page embeds its JSX and transforms it in the browser with pinned
React 18.3.1 + Babel 7 (classic runtime), the same setup as Playground v1.1.
Custom icon set in icons/ (bold N, per the always-custom-icon rule).

## Live

**Open it:** https://nexus-apps-doublea.netlify.app

Repo: https://github.com/AntManThePro/nexus-apps
Hub: https://mynexus.world

## How to use

1. Open the live link above on your phone or computer (internet needed — React + Babel load from CDN).
2. Tap a card. Each card opens one standalone tool; use your browser Back button to return to the hub.

- **NEXUS Cognitive** (`/data-stream`) — portfolio AI in local, on-device mode. Pick pitch, battle, or architect and run it; no cloud call.
- **Truly Unruly** (`/truly-unruly`) — self-evolving chaos game. Play a round, watch score/chaos and the mutation log, try boss mode.
- **NEXUS Artwork** (`/artwork`) — artwork inventory, listings, gallery, dashboard. Starts empty on purpose; add a piece to try it.
- **Latency Cascade Simulator** (`/latency-simulator`) — field-ops lateness visualizer. Move through cascade, routes, and timeline to see the knock-on effect.
- **NEXUS Architect** (`/architect`) — real-time systems design. Click a node to select it, drag to rearrange.

Fine print: there's a goofy Easter egg on the hub page — tap the tiny green dot in the footer three times and the crew signs the wall. Not perfect, just real.
