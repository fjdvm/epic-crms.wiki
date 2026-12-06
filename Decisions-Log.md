# Decisions Log

The owner's decisions that shape CREOMS, newest first. Each one is reflected in `AGENTS.md` and on the pages linked here.

| Date | Decision | See |
|---|---|---|
| 6 Dec 2026 | **Failed Lalamove deliveries:** a failure after pickup is recorded by itself, opens a Ticket and alerts Fulfilment and every Manager-level person. The Customer chooses a refund (a Manager approves; delivery fee kept) or a redelivery, paid by a Xendit link a Manager sends. Emails follow Lalamove's events only. A manual booking is marked delivered with the courier's link, not a photo; Lalamove's are marked by Lalamove (#904, storefront #484). | [[Delivery]] |
| 6 Dec 2026 | **A Customer's Cancel follows the phase:** in To pay it cancels at once; in To ship it is a request that only a Manager decides, and the Managers are emailed (approving refunds a paid Order through Xendit); from To receive on, the Customer cannot cancel. A late Xendit payment is checked with Xendit when the Customer comes back, so a paid Order still moves to To ship. | [[Orders]] |
| 6 Dec 2026 | **Order phases in both apps:** To pay, To ship, To receive, Completed, Failed, Cancelled, Returns, All, worked out from the status and never stored. Cash on Delivery waits in To pay until Staff confirm it. The storefront adds To rate; Delivery has no To pay (#896, storefront #469). | [[Orders]] |
| 4 Dec 2026 | **Store pickup hidden** on the storefront (FAQ and product page); checkout is delivery-only. The FAQ, Terms, Privacy and Return & Refund pages were rewritten for the current workflow (storefront PR #419). | [[Returns Policy]] |
| 4 Dec 2026 | **Rejecting or cancelling any Order is a Manager decision.** Staff send "Request approval" with a reason; the Order stays as it is until a Manager approves (#864). | [[Orders]] |
| 2 Dec 2026 | The Return page offers only **Refund through Xendit**; a refund Xendit cannot send is recorded by hand only on Transactions. | [[Refunds]] |
| 1 Dec 2026 | Payment accounts and method switches are **hidden from Commerce Settings** (code and saved rows kept). | [[Commerce Settings]] |
| 1 Dec 2026 | Every CREOMS action reaches the audit logs under its real name; one event per fact. | [[Audit Trail]] |
| 1 Dec 2026 | The Customer sees the rider on Track Order; both apps draw their own map with the road route. | [[Delivery]] |
| 30 Nov 2026 | **Staff open AI insights** (with Feedback, complaint themes and Copilot) exactly as Managers do. | [[AI Insights]] |
| 30 Nov 2026 | Sidebar regrouped into **Overview, Business, Support, Manage**; Payments → **Transactions** (`/transactions`) and Fulfilment → **Delivery** (`/delivery`), with permanent redirects. | [[Glossary]] |
| 30 Nov 2026 | **Online Orders pay first** on Xendit at checkout; Staff never confirm them. | [[Order Lifecycle]] |
| 30 Nov 2026 | **Manual payment proofs retired** (#826). | [[Transactions]] |
| 30 Nov 2026 | Cancelling a paid Order refunds it; Staff request approval. All refunds go through Xendit after a Manager approves. | [[Refunds]] |
| 30 Nov 2026 | **Book Lalamove now** from the Customer's checkout pin; a Lalamove booking reported Completed marks the Order delivered. | [[Delivery]] |
| 30 Nov 2026 | Returns policy: damaged, defective or spoiled products, verified with photos and a video of the batch code and expiry; courier damage not covered. | [[Returns Policy]] |
| 29 Nov 2026 | **Admin acts as a Manager** in CREOMS, keeping sole control of the Portal. Portal Modules mirror the sidebar. | [[Roles and Permissions]] |
| 29 Nov 2026 | Senior/PWD **ID checks live in Approvals** under Management (Manager-only). | [[Approvals]] |
| 25 Nov 2026 | **Desktop layout everywhere**, phones included (fixed 1280 px). | [[Development Setup]] |
| 23 Nov 2026 | **CEO, VP, CREOMS Manager and General Manager have the same access**; the CEO's separate final approval over a limit was removed. One Manager approval is final. | [[Approvals]] |
| 23 Nov 2026 | OCR and a vision model may read Senior/PWD ID photos in the background (the **ID reader**). | [[AI Rules]] |
