# Approvals

**Sidebar:** Manage → Approvals · **URL:** `/approvals` · **Module:** Management · **Who:** Manager-level only (Staff never open it)

Everything waiting for a person: ID checks, refunds, cancellations, write-offs, Returns and shop prices.

![Approvals](images/approvals/approvals.png)

## On the page

- Tiles: **Waiting** (and how old the oldest is), **Money at stake**, **Approved today**, **Declined today**.
- Tabs: Waiting, Approved, Declined, All. Type chips: ID checks, Refunds, Cancellations, Write-offs, Returns, Shop prices.

## Request types

| Type | Comes from |
|---|---|
| Cancel and refund paid order | Orders |
| Customer asked to cancel | The storefront, when a Customer cancels a To ship Order (Managers are emailed) |
| Cancel after dispatch · Cancellation refund and stock | Orders / Delivery |
| Approve return · Reject return · Refund · Replacement · Decide return | Returns |
| Extend return window · Change refund destination | Returns |
| Write-off | Returns inspection, failed deliveries |
| Shop price | Products |
| Senior/PWD ID check | The storefront, when a Customer uploads an ID |

## How an approval works

1. Staff try a Manager-only action and use **Request approval…** with a reason. Every Manager is notified.
2. A Manager opens the request and clicks **Approve** or **Decline**.
   - **Decline** needs a reason; the requester sees it at once.
   - **Approve** on a money decision says how much is paid or written off and that your name and the time are recorded.
3. The requester is notified and carries out the approved action, which must match what was approved (same target and amount).

**One Manager-level approval is final at any amount.** There is no second CEO step. Old requests still waiting for "CEO" can be finished by any Manager.

Money decisions wait for the server (spinner "Approving…"); other decisions and every decline update at once.

## Senior/PWD ID checks

Open a check from the **ID checks** chip (`/approvals?type=id-check`). The check page (`/customer-profiles/senior-pwd/[id]`) shows:

- the **ID photo** (zoom and rotate; the back if sent);
- **Read from the photo**: confirm the full name and the expiry date. The ID number is shown only on the photo and never stored;
- the **ID reader** panel: background AI findings such as *photo unreadable*, *possibly edited*, *name not matching the account*, *expired*, *different ID type*, *typed number differs*, *photo like one from another account*. The reader only points things out; you decide.
- a warning if the same ID number is already used by another account.

Actions: **Approve** (only after the name and expiry are confirmed and the name matches; the Customer is emailed and gets the discount until the ID expires), **Decline** (the Customer sees your reason and the photo is deleted), and on decided checks **Override** and **Revoke**. None of these are optimistic. See [[Senior PWD Discount]].
