# Integrations

```mermaid
flowchart LR
  CREOMS -- "PKCE sign-in, validate, systems" --> Portal
  CREOMS -- "Bearer + signed credential" --> Storefront
  Storefront --> Xendit
  Storefront --> Lalamove
  CREOMS -- "caller key" --> Gateway[API gateway]
  Gateway -- "audit log, emails, files, WebSockets" --> Services[(shared services)]
  IMS -- "JWT push" --> CREOMS
  POS -- "JWT read" --> CREOMS
  CREOMS -- "text / vision" --> AI[Groq · Gemini]
```

## Portal (sign-in)
- `/api/portal/login` creates a PKCE verifier and sends the browser to the Portal's authorize endpoint.
- `/api/portal/callback` exchanges the code server-to-server, stores only an opaque handle in an httpOnly cookie, audits the sign-in and returns to the requested page.
- Every request validates the handle with the Portal (5 s timeout) and gets the staff profile and Module decision.
- `/api/portal/logout` clears the cookie and ends the central session. `/api/portal/systems` feeds the module switcher.
- Tests use a fake Portal (`tests/fake-portal.ts`) that follows the Portal's handoff contract.

## Storefront internal API (`lib/storefront.ts`)
The storefront owns Orders and customer data and holds the **Xendit and Lalamove keys**; CREOMS never does. CREOMS calls it with a short-lived credential signed with `CREOMS_SERVICE_SECRET`, scoped per resource, with strict timeouts and response validation.

| Area | Calls |
|---|---|
| Orders | status moves (confirm, pack, dispatch, deliver), courier details, resend email, COD collection, failed delivery, cancellation and cancel requests, refund window, refund |
| Lalamove | book from the checkout pin and locked quote; read live booking details and the road route |
| Returns | status, inspection, replacement order, refund destination, refund |
| Refunds (Xendit) | list, check, retry, record manual |
| Xendit ledger | transactions list and detail |
| Products | stock and products |
| Senior/PWD | approve, decline, override, revoke |

The storefront sends every Customer email. Refund calls are never retried automatically.

## API gateway (`lib/gateway.ts`)
CREOMS calls the shared gateway as the "crms" caller for:
- **audit events** (with an idempotency key);
- **app emails** (owner alerts, ticket emails);
- **files**: direct uploads to storage with signed, expiring references; temporary evidence promoted to permanent only after the storefront confirms;
- **WebSocket tickets** for live updates and the staff "changed" nudge.

## Couriers
Lalamove is booked through the storefront. Lalamove and Grab tracking pages are embedded only if they are https pages on those couriers' domains. Lalamove pushes no rider position and CREOMS never polls one.

## IMS stock feed
`POST /api/internal/ims-stock` (and `DELETE`) — the IMS pushes each product's figures (price, quantity, reserved, available, version) with an HS256 JWT (`iss: ims`, `aud: creoms-stock`, `scope: stock:push`, ≤ 15 min). Older versions are ignored. This is the only way stock changes. Secrets can be rotated with a `_PREVIOUS` key.

## POS sales feed
`GET /api/internal/pos-sales?from=YYYY-MM-DD&to=YYYY-MM-DD` (Manila dates, ≤ 366 days) — the POS reads online sales in centavos, per product and size, with a JWT (`iss: pos`, `aud: creoms-sales`, `scope: sales:read`).

## AI
- Text: **Groq** first, **Gemini** second (`lib/ai/structured.ts`). A provider with no key or model is skipped. One bounded attempt per model, temperature 0, 20 s timeout, zod-validated output; prompts are never logged.
- Vision (Proof reader, ID reader): Gemini only.
- OCR: tesseract.js (server for the ID reader; browser to pre-fill the ID check).

## Maps and addresses
- Delivery maps: Leaflet with OpenStreetMap tiles; the road route comes from the storefront.
- AI insights area map: bundled Philippine province and city shapes.
- Address picker: a bundled Philippine Standard Geographic Code list served by `/api/psgc` (no outside call).
