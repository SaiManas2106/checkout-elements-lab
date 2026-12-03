# Checkout Elements Lab

A company-neutral React/TypeScript/Vite checkout integration prototype. It uses a mock order API and synthetic data, with no real payment processing, card data or merchant deployment.

## Run
`npm ci`, `npm run api`, `npm run dev`. For iframe demo also run `npm run dev -- --port 5174`. Open http://127.0.0.1:5173. `npm test`, `npm run build`, `npx playwright install chromium`, `npm run test:e2e`.

## Design
Shared React checkout and scoped design tokens/styles render inside a Shadow DOM Web Component and a cross-origin sandboxed iframe. The receiver checks origin, source and payload; sender has a fixed allowlisted parent. CSP and production origin configuration remain deployment responsibilities. Local demo uses HTTP and loopback origins only.

English/EUR and Swedish/SEK content, native consent controls, visible keyboard focus, live status and error feedback. No claim of WCAG certification. Mock API owns amounts and rejects changed payloads for existing idempotency keys. Stores reset on restart; no authentication, inventory or real payment handling.

## Measurement
Stable A/B assignment and variant-tagged success/failure events demonstrate instrumentation, not a real experiment or conversion uplift. LCP samples use PerformanceObserver; no measured Core Web Vitals improvement or production telemetry is claimed. Console events contain no entered personal data.

## Boundaries
No actual card entry. No merchant authentication, persistent database, production infrastructure, refund or settlement flows. Not production-ready payment software. No professional mentoring, high-traffic deployment or customer adoption is claimed.

## Verified locally
- TypeScript check and Vite production build passed.
- Three Vitest tests passed for message trust boundaries, currency formatting and deterministic experiment assignment.
- Six Playwright tests passed using installed Google Chrome: consent and confirmation, localised Shadow DOM UI, actual two-origin iframe completion, failed-request retry identity, API-owned prices/idempotency conflict, and forged-message rejection.
- npm dependency audit after updating Vitest reported zero known vulnerabilities at verification time.

Use CHECKOUT_BROWSER to select an installed Chromium-compatible browser executable if desired; CI installs Playwright Chromium. No Firefox/Safari or mobile-device compatibility claim is made.
