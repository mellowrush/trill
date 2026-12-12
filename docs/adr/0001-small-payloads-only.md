# ADR-0001: Chirps carry links and short notes only (≤140 bytes)

## Status
Accepted — 2026-12-12

## Context
A chirp could carry anything from a URL (~30 bytes, <2s of audio) to arbitrary files (minutes of audio, chunking, reassembly, resend logic). Full file transfer would turn the modem itself into the project and delay the core experience.

## Decision
v1 chirps carry links and short notes only, capped at ~140 bytes, transmitting in under ~2 seconds.

## Consequences
- The magic moment stays instant and reliable.
- The modem stays simple; no chunking/reassembly protocol in v1.
- File transfer is explicitly out of scope. If ever revisited, it becomes a separate mode (multi-chirp chunked transfer), not an extension of the v1 format.
