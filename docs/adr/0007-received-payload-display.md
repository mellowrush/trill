# ADR-0007: Received payloads never auto-open; links render as preview cards

## Status
Accepted — 2026-12-12

## Context
A listener can receive a chirp from anyone in earshot, including strangers. Auto-opening beamed URLs is an abuse vector (rickrolls at best, phishing at worst) that could define the product's reputation. Maximum-magic auto-open was rejected against safety.

## Decision
Nothing received ever auto-opens. Links render as a preview card; notes display inline. Opening is always a deliberate tap.

## Consequences
- Preview cards degrade gracefully: online, the card can fetch page title/metadata; offline (core case, ADR-0004), it shows domain + raw URL only.
- One extra tap of friction in the magic moment — accepted as the cost of trust.
- The tap-target UI becomes a designed moment (card animation on receive) so the friction feels like ceremony, not a speed bump.
