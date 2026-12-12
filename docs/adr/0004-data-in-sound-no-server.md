# ADR-0004: The chirp carries the data itself — no server, no lookup

## Status
Accepted — 2026-12-12

## Context
A chirp can either contain the full payload (data-in-sound) or carry a short code that a server resolves (like a URL shortener). Server-codes enable analytics, edit-after-send, and larger payloads, but require internet on both sides and make the "magic" dishonest — the sound becomes a handshake, not the medium.

## Decision
The sound itself contains the complete payload. There is no server, no database, no account system. The product works fully offline and air-gapped.

## Consequences
- The demo story is bulletproof: "no network, no pairing, no servers — the sound IS the data."
- Payload is hard-capped by physics (~140 bytes at ~2s airtime).
- No analytics, no edit-after-send, no revocation. A chirp, once played, is gone.
- The wire format should reserve room for a future server-code mode without breaking v1 listeners (version bits), so the decision is hard to reverse only in one direction.
- Privacy story is trivially clean: nothing ever leaves the room.
