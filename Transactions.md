# Transactions

**Sidebar:** Business → Transactions · **URL:** `/transactions` (old `/payments` redirects) · **Module:** Payments · **Who:** Staff and Managers; refund actions are Manager-only

Every line from Xendit (payments, payouts, refunds, top-ups) plus the Cash on Delivery collected, with Xendit's live balance.

![Transactions](images/transactions/transactions.png)

## On the page

- **Period:** Today, 7 days, 30 days (default), All time.
- Cards: **Top up**, **COD payments** (collected and still to collect), **Online payments**, **Balance** (Xendit's live balance; *test mode* while on sandbox keys).
- Tabs: All, Payment, Payout, Refund, Others. Search by reference, Order no., channel or customer; filter by status, type and method.
- Columns: Created, Status (Successful / Pending / Failed), Amount, Type (Online payment, Cash on delivery, Top up, Refund, Payout, Other), Method, Reference. The Refund tab adds *Refund for*, *Customer* and *Approved by*.

## How payments arrive

- **Online (GCash, Maya, bank):** the Customer pays on Xendit's page straight from checkout. Xendit's webhook (received by the storefront) marks the Order paid and emails a receipt. Nobody marks these paid by hand.
- **Cash on Delivery:** the rider collects; Staff record the cash collected on [[Delivery]].
- Manual payment proofs were **retired on 30 Nov 2026**: Customers cannot send one and nobody checks one.

## Refunds

Every refund goes through Xendit after a Manager approves it, and appears once here. See [[Refunds]] for the whole flow.

| Refund status | Meaning |
|---|---|
| Waiting for the Customer's account | Xendit needs an account to pay out to; the Customer has been emailed a link |
| On its way | Sent to Xendit, not settled yet |
| Sent | Xendit's webhook confirmed it |
| Failed | Xendit refused it |
| Sent by hand | A Manager recorded a manual transfer with proof |

Manager-only row actions (all wait for the server; none are optimistic):

- **Check with Xendit** (Pending) — asks Xendit for the current status. It never sends the money twice.
- **Retry** (Failed) — sends the refund again.
- **Record sent by hand** (Failed, or waiting for an account) — upload the transfer screenshot and enter the reference. This is the only place a refund is recorded by hand.

## Transaction detail

![Transaction detail](images/transactions/transaction-detail.png)

Read-only: amount, type, channel, reference, Order, Customer, when it was collected or paid, and the breakdown (subtotal, delivery fee, total, cash collected).
