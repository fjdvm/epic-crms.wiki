# API Reference

Route handlers under `app/api/`. Most screens use server actions instead; these routes exist for files, feeds, jobs and other systems.

**Auth types:** *Session* = Portal session plus the Module named · *Cron* = `Authorization: Bearer $CRON_SECRET` (timing-safe) · *JWT* = signed service credential · *Secret* = a shared bearer secret.

## Health and sign-in

| Path | Methods | Purpose | Auth |
|---|---|---|---|
| `/api/health` | GET | Liveness (no database) | None |
| `/api/ready` | GET | Readiness: checks both databases; 503 if either fails | None |
| `/api/portal/login` | GET | Start the PKCE handoff | None |
| `/api/portal/callback` | GET | Exchange the code; set the session cookie | State + PKCE |
| `/api/portal/logout` | POST | Clear the cookie; Portal logout | Cookie |
| `/api/portal/systems` | GET | Systems this user can open | Session |
| `/api/dev/role` | GET | Switch the dev-bypass Role (`staff`, `manager`, `admin`, `ceo`, `vp`) | Dev only (404 otherwise) |

## Pages and files

| Path | Methods | Purpose | Auth |
|---|---|---|---|
| `/api/dashboard/pdf` | GET | Dashboard Summary PDF | Session (Overview) |
| `/api/dashboard/ai-insights` | POST | Dismiss / mark an insight helpful | Session (Overview) |
| `/api/dashboard/ai-insights/evidence` | GET | Records behind an insight | Session |
| `/api/dashboard/ai-insights/pdf` | GET | AI insights PDF | Session |
| `/api/dashboard/ai-insights/advisor` | GET, POST | Copilot: questions left (GET); streamed answer (POST) | Session, daily cap |
| `/api/dashboard/unusual-activity` | GET, POST | List or dismiss unusual activity | Session (Overview) |
| `/api/dashboard/unusual-activity/explain` | POST | AI explanation | Session |
| `/api/feedback/complaint-themes` | POST | Make or remake complaint themes | Session (Feedback area) |
| `/api/orders/[id]/packing-slip` | GET | Packing slip PDF | Session (Fulfilment) |
| `/api/orders/product-image` | POST | Upload a shop product image | Session (Orders or Products & Stocks) |
| `/api/payment-accounts/[id]/qr` | GET | A payment account's QR image | Session (Management, Manager) |
| `/api/psgc` | GET | Address picker options | Session |
| `/api/returns/[id]/flag-explanation` | POST | AI explanation of a Return flag | Session (Returns) |
| `/api/tickets/choices` | GET | Customer and Order search for a new Ticket | Session (Customer Support) |
| `/api/tickets/summary` | POST | AI Ticket summary | Session (Customer Support) |

## Other systems and jobs

| Path | Methods | Purpose | Auth |
|---|---|---|---|
| `/api/internal/ims-stock` | POST, DELETE | IMS pushes or removes a product's stock | JWT (IMS) |
| `/api/internal/pos-sales` | GET | Online sales feed for the POS | JWT (POS) |
| `/api/payment-methods` | GET | Which online methods the storefront may offer | Secret (`CREOMS_SERVICE_SECRET`) |
| `/api/cod/amount` | POST | Read/change the COD flag amount (Portal Settings) | Portal handle, Manager |
| `/api/notifications/signal` | POST | Storefront "something changed" signal via the gateway | Secret (`CREOMS_SIGNAL_SECRET`) |
| `/api/notifications/sync` | POST | Full notification sync (backstop) | Secret (`CREOMS_SYNC_SECRET`) |
| `/api/cron/ai-insights` | GET | Morning AI insights run | Cron |
| `/api/cron/feedback-analysis` | GET | Feedback sentiment | Cron |
| `/api/cron/proof-reader` | GET | Backstop refund-proof reader | Cron |
| `/api/cron/id-reader` | GET | Backstop Senior/PWD ID reader | Cron |
| `/api/cron/pending-audits` | GET | Deliver queued audit events | Cron |
