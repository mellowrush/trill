# ADR-0002: Chirps are audible by default, with a designed musical identity

## Status
Accepted — 2026-12-12

## Context
Two options: audible tones (work on every speaker/mic, no exceptions) or near-ultrasound 18–19 kHz (mostly inaudible, but many phone speakers emit it weakly and reception is unreliable). Audibility is also a branding opportunity: the chirp can be a sound logo.

## Decision
Chirps are audible by default. Their musical identity is designed deliberately — the chirp IS the brand. A silent/near-ultrasonic mode may be added later as a per-chirp option, but is not in v1.

## Consequences
- Maximum hardware compatibility from day one.
- The product has a recognizable sonic signature; every demo is also an ad.
- Sound design becomes a first-class workstream, not an afterthought.
- Silent mode deferred: requires per-device capability testing we don't want in v1.
