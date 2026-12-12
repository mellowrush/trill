# ADR-0005: Ship v1 on ggwave behind our own interface; own modem as v2

## Status
Accepted — 2026-12-12

## Context
The modem (bytes↔sound engine) is either adopted (ggwave: proven C++ core with JS/WASM builds, FSK + Reed-Solomon, ~8–16 bytes/sec) or built from scratch in TypeScript (stronger engineering story, weeks of DSP before the first chirp).

## Decision
v1 uses ggwave, wrapped behind our own `Modem` interface so the engine is swappable. v2 replaces it with our own TypeScript modem as a standalone engineering milestone.

## Consequences
- The magic moment is demo-able in days, not weeks.
- The interface boundary forces clean architecture from the start and makes the v2 swap a drop-in.
- v2 "I built the modem" remains a credible portfolio story — arguably better, because it's framed as a re-implementation with a working reference.
- Risk accepted: ggwave's protocol details (tone spacing, markers) constrain how musical the v1 chirp can sound. Full sound-design freedom arrives with the v2 modem.
