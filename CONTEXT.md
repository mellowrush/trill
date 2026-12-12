# CONTEXT — Trill Glossary

**Trill** is the product name: a QR code you can hear. Named for the musical ornament. Domain language below; no implementation details.

## Core terms

- **Chirp** — a short, audible sound transmission that carries a small payload (≤140 bytes) from one device to nearby devices through the air. The unit of everything this project does.
- **Payload** — the data inside a chirp: a link or a short note. Never files, never large data (ADR-0001).
- **Sender** — the device that plays a chirp aloud through its speaker.
- **Listener** — a device with the web app open, microphone active, continuously listening for chirps. Zero install; a browser tab or installed PWA (ADR-0003).
- **The magic moment** — the core experience: a sender plays a ~2-second chirp and every listener in earshot instantly has the payload. No pairing, no network, no accounts.
- **Sound logo** — the designed musical identity of the chirp: a short composed motif that wraps the data burst — a recognizable "hello" before the data, a resolving cadence after. The chirp is audible by default and meant to be recognizable, like a startup chime (ADR-0002, ADR-0006).
- **Silent mode** — a future option: near-ultrasonic chirps (18–19 kHz), mostly inaudible, less reliable on phone hardware. Not in v1.
- **Catch** — a chirp as received by a listener. Catches live in session memory only: visible while the tab lives, gone on close. Nothing is persisted, synced, or uploaded. There is no history feature.
