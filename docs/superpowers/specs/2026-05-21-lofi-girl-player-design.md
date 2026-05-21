# Lofi Girl Player — Design Spec

**Date:** 2026-05-21

## Overview

A minimal static web page that streams the Lofi Girl YouTube live stream. Solves YouTube's embed restriction (error 150) by fetching the HLS stream URL via the Piped API and playing it natively with HLS.js — no server required.

## Goals

- Play the Lofi Girl 24/7 live stream reliably
- Full-screen video background aesthetic
- Volume control
- Links to YouTube, GitHub, Buy me a Coffee
- Deployable to any static host (Netlify, GitHub Pages, Vercel)

## Non-Goals

- Multiple channels / playlist
- Ambient sound overlays
- Mobile app

## Technical Approach

### Stream Playback

YouTube blocks embedding of the Lofi Girl stream (error 150). Solution:

1. On page load, fetch stream info from Piped API:
   `GET https://pipedapi.kavin.rocks/streams/jfKfPfyJRdk`
2. API returns JSON with `hls` field — the HLS manifest URL.
3. HLS.js (loaded from CDN) attaches to a `<video>` element and loads the manifest.
4. The `<video>` element is fullscreen background (`position: fixed; width: 100%; height: 100%; object-fit: cover`).

### Fallback Chain

If the primary Piped instance is unavailable:
1. Try `pipedapi.adminforge.de/streams/jfKfPfyJRdk`
2. Try `piped-api.garudalinux.org/streams/jfKfPfyJRdk`
3. If all fail: hide video, show centered error message with "Open on YouTube" button linking to `https://www.youtube.com/watch?v=jfKfPfyJRdk`

### Volume Control

Native HTML5 `<video>` volume is controlled directly via `videoElement.volume = slider.value / 100`. No Web Audio API needed.

Volume persists in `localStorage` across page refreshes.

## Layout

```
┌─────────────────────────────────────────────┐
│ LOFI GIRL                          ● LIVE   │  ← top overlay
│ beats to relax / study to                   │
│                                             │
│         [fullscreen video background]       │
│                                             │
│                                             │
│ ▓▓▓▓▓▓▓▓▓▓▓░░░░  ▶ YOUTUBE ⊙ GITHUB ☕    │  ← bottom overlay
└─────────────────────────────────────────────┘
```

- Top-left: Title + subtitle (monospace, warm beige `#c8a87e`)
- Top-right: Live badge (red dot + "LIVE")
- Bottom gradient overlay (black, transparent to opaque)
- Bottom-left: Volume icon + slider (warm accent)
- Bottom-right: YouTube / GitHub / Buy me a Coffee links

## Visual Style

- Background: `#0f0f0f`
- Accent color: `#c8a87e` (warm beige)
- Secondary text: `#6a5a4a`
- Font: monospace for labels/links, Georgia serif for title
- No borders, minimal UI — video is the focus

## File Structure

```
index.html   — markup, inline JS for stream loading and controls
style.css    — layout, overlay, volume slider styling
```

HLS.js loaded from CDN: `https://cdn.jsdelivr.net/npm/hls.js@latest`

## Deployment

Drop `index.html` + `style.css` into any static host. No build step, no dependencies to install.
