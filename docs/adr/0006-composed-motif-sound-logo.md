# ADR-0006: The chirp is a composed motif wrapping the data burst

## Status
Accepted — 2026-12-12

## Context
The audible chirp (ADR-0002) needs a sonic character. Options ranged from retro-modem screech to organic bird-call timbres to soft minimal tones. v1's engine (ggwave, ADR-0005) constrains the data burst itself to rapid tones in ~1.9–6 kHz, but we control what surrounds it.

## Decision
Each chirp is a tiny composition: a recognizable opening motif ("hello"), the data burst in the middle, a resolving cadence at the end. Designed and musical, not raw modem noise.

## Consequences
- Brand lives in the ear: people recognize the product from across a room.
- The sound designer role is real work in v1 — composing within engine constraints, not after them.
- Full musical control (data tones mapped onto scales/timbres) is deferred to the v2 modem (ADR-0005); v1's motif is composed AROUND the burst.
- The motif doubles as a practical signal: it tells listeners a chirp is starting, and can serve as the decoder's attention trigger.
