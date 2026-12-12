# ADR-0008: React + TypeScript + Vite + PWA, no backend

## Status
Accepted — 2026-12-12

## Context
Trill is a single-page web app, installable as a PWA, with no server component (ADR-0004). Vue was the other serious candidate; the owner chose React.

## Decision
v1 is built with React 18+ / TypeScript / Vite, with vite-plugin-pwa for installability. Hosting is static (Cloudflare Pages or GitHub Pages).

## Consequences
- The entire product ships as static files; deployment is a CDN push.
- The modem layer (ggwave WASM behind our `Modem` interface, ADR-0005) is framework-agnostic, keeping the v2 engine swap and any future framework change isolated from DSP code.
- Audio code (Web Audio API, AudioWorklet) lives outside the React tree; React owns UI state only.
