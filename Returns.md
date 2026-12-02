# Returns

**Sidebar:** Business → Returns · **URL:** `/returns`, `/returns/[id]` · **Module:** Returns · **Who:** Staff and Managers (decisions are Manager-only)

Customers' requests to refund or replace Order items. Read the shop's [[Returns Policy]] first.

![Returns list](images/returns/returns-list.png)

## The list

- Cards: **Open returns**, **Return rate**, **Refunded this month**, **Replaced this month**.
- Tabs: Pending Review (default), Awaiting Return, Returned, Refunded, Replaced, Rejected.
- Search by Return no., customer, Order or product; filter by resolution and status.
- **Flags** such as *3+ Returns in 90 days* or *Similar photo* (a photo already used on another Return) are prompts to double-check. They never block or decline a Return.

## A Return's page

| Staff | Manager |
|---|---|
| ![Return as Staff](images/returns/return-pending-staff.png) | ![Return as Manager](images/returns/return-pending-manager.png) |

Cards: **Flags** (Managers can **Explain this flag** with AI), **Reason** (with the label's batch code and expiry and whether it was within the return window), **Items**, **Evidence** (photos, video, the delivery photo), **Refund sent**, **Order**, **Refund destination**, **Replacement Order** and **History**.

## Step by step

### 1. Staff: QA check

On a Return in *Pending Review*, Staff click **Request approval · decide return** and record the QA check:

- Does the photo support the reason?
- Batch code visible and matches? Expiry date visible and matches?
- What caused it: **Product fault** (covered) or **Courier damage after a proper handover** (not covered)
- A note for the Manager

### 2. Manager: decide

- **Decide return:** Reject, Refund or Replacement, and whether the goods must come back.
- **Courier damage…** → **Decline and open Ticket**: declines the Return and opens a Support Ticket so the team helps the Customer raise it with the courier.

### 3. Goods come back

**Mark goods received**, then the **inspection**: set each item to **Sellable** (goes back to stock at once) or **Damaged**, then **Save inspection**. This cannot be changed later. For damaged items, Managers **Write off damaged items**; Staff **Request approval to write off**.

### 4. Settle

- **Refund through Xendit** (Managers). Option: *Also refund the Delivery fee*, with a reason. The Return page has **no refund by hand**; if Xendit cannot send it, a Manager records it on [[Transactions]].
- **Send replacement** → **Create Replacement Order**: a ₱0 Order packed and dispatched like any other; the shop pays the courier. The Return completes once it is delivered.
- Staff can carry out steps a Manager already approved (e.g. *Carry out approved replacement*).

### Refund destination

Where a refund goes (GCash, Maya or bank). Managers use **Change destination…**; Staff use **Request approval to change…**. The Customer must have confirmed the new account.

**Nothing on the Returns page is optimistic:** every action waits for the server.
