# Audio protocol

## Modem
- All encode/decode goes through the `Modem` interface.
- v1: ggwave (WASM/JS), "fast" protocol.
- v2: our own TypeScript FSK modem, a drop-in replacement for v1.

## Wire format
- Max payload: 140 bytes per chirp (~2 s airtime).
- Header reserves version bits; one value is held for a future server-code mode.
- TODO: byte layout, payload types (link / note), error handling.

## Testing
Cover every modem with encode → decode round-trip tests in Vitest.