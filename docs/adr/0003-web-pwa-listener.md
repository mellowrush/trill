# ADR-0003: The listener is a web page (PWA), always-listening once opened

## Status
Accepted — 2026-12-12

## Context
Browsers cannot capture mic audio in the background, so a listener must have something open before a chirp happens. Options: web page, native app, or hybrid. Native apps add install friction that kills the magic moment for first-time receivers.

## Decision
The listener is a web page that listens continuously once opened, installable as a PWA for one-tap return. No native app in v1.

## Consequences
- Zero-install receiving: the demo works on any phone in the room immediately.
- The listening-state UI must be beautiful — it's the screen people keep open; it carries the product's feel.
- Known limitation: no background listening. If the product proves out, a native companion app becomes the fix.
- Mic-permission UX and autoplay policies become critical-path design problems.
