# Trill — v1 Plan

*A QR code you can hear. One device plays a ~2-second musical chirp; every device in earshot with the page open instantly has the link or note. No pairing, no network, no accounts, no server.*

## Decisions (see docs/adr/)

1. **0001** — Payloads: links & short notes only, ≤140 bytes, <2s airtime.
2. **0002** — Audible by default; the chirp is the brand (sound logo). Silent/ultrasonic mode later.
3. **0003** — Listener = web page, always-listening once opened, installable PWA. No native app in v1.
4. **0004** — Pure data-in-sound. Offline, air-gapped, no server. Wire format reserves version bits for a future server-code mode.
5. **0005** — v1 modem = ggwave (WASM/JS) behind our own `Modem` interface; v2 = our own TypeScript FSK modem.
6. **0006** — Sound logo = composed motif wrapping the data burst: opening "hello", data, resolving cadence.
7. **0007** — Catches never auto-open. Links → preview card (title if online, domain+URL offline); notes inline.
8. **0008** — React + TypeScript + Vite + vite-plugin-pwa. Static hosting. Audio code outside the React tree.
9. Catches live in session memory only — no history, nothing persisted (CONTEXT.md).

## Milestones

- **M1 — spike**: bare page, ggwave wired in. Device A chirps a link, device B catches and displays it. Proves the physics on real phone hardware.
- **M2 — the magic moment**: real UI. Sender composes link/note → chirps with motif. Listener screen: catch cards, session memory. Designed listening state.
- **M3 — ship it** (only after real humans play with M2): PWA install polish, landing page + demo video, README with the story.

## v2 horizons (not committed)

- Own TypeScript FSK modem replacing ggwave (the "built it myself" milestone).
- Silent/near-ultrasonic mode with per-device capability test.
- Full musical control: data tones mapped onto scales/timbres.
- Server-code fallback mode for larger payloads (format already reserved).

## Open threads

- Sound logo composition: the actual notes of the motif. Needs a listening session, not a meeting.
- Domain name + final visual identity (follows the sound logo).
