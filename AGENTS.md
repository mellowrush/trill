# trill

A QR code you can hear: one device plays a ~2-second musical chirp, and every device in earshot with the page open gets the link or note. No pairing, no network, no accounts, no server.

Stack: Vite + React + TypeScript. This project uses pnpm.

## Constraints
- Fully client-side and offline. No server, network calls, accounts, tracking or analytics.
- Must work in mobile Safari and Chrome, including mic-permission and audio-autoplay handling.
- Payload is capped at 140 bytes per chirp (~2 s airtime with ggwave's "fast" protocol).
- Code talks to audio only through the `Modem` interface. v1 wraps ggwave (WASM/JS); v2 will be our own TypeScript FSK modem, so nothing outside the modem may depend on ggwave.
- The wire format reserves version bits for a future server-code mode. Keep them.

## Before finishing
Run `pnpm typecheck && pnpm test` (Vitest) and fix any failures.

## More docs
- Audio work (wire format, framing, modem): see [docs/AUDIO_PROTOCOL.md](docs/AUDIO_PROTOCOL.md).
- TypeScript style: see [docs/TYPESCRIPT.md](docs/TYPESCRIPT.md).
- Commits: only when asked, in Conventional Commits format. Details in [docs/GIT.md](docs/GIT.md).

## Plan Mode

- Make the plan extremely concise. Sacrifice grammar for the sake of concision.
- At the end of each plan, give me a list of unresolved questions to answer, if any.