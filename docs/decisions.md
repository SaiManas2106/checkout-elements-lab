# Decisions and verification

## React plus Web Component
One checkout implementation renders both directly and inside Shadow DOM. Shadow DOM protects style boundaries; it is not a security sandbox. Merchant demo deliberately supplies conflicting inherited text styling. Custom elements use the platform API, without Lit.

## Cross-origin embedding
The local demo runs Vite on ports 5173 and 5174. The sandboxed iframe permits scripts and its own origin so React can call its same-origin API proxy. It cannot navigate the parent. Incoming messages require exact origin, iframe window identity and a typed payload. A frame only renders for an allowlisted parent query parameter. Production CSP frame-ancestors and HTTPS are still required and are not implemented here.

## Duplicate handling
A useRef guard blocks repeated frontend submissions and the API maps idempotency keys to validated payload fingerprints. A lost-response retry retains the key; a changed payload receives 409. This is single-process, in-memory demo behavior, not a distributed payment guarantee.

## Localisation and experiments
English/EUR and Swedish/SEK use fixed synthetic catalogue amounts; there is no exchange-rate calculation. Variant assignment is deterministic and events label the variant. There is no real A/B experiment or evidence of conversion improvement.

## AI assistance
Built with Codex assistance. Implementation and tests are reviewed together. A locale change can alter the currency and therefore the order intent; React keys now reset the form state when locale changes, instead of reusing an idempotency key for different payloads. Scope and source checks, not just message shape, are tested for embedded notifications.
