# Order Lifecycle

From checkout to delivery, and who does each step. Returns and Tickets start after delivery; see [[Returns Policy]] and [[Tickets]].

- The **storefront owns the Order** and sends every email. CREOMS asks the storefront to make each change; a failed email never undoes the change, and Staff can **Resend**.
- **Online payment** (GCash, Maya, bank) goes through Xendit at checkout: the button says *Pay*, the fee, discount and total are fixed there, and no Staff confirmation is needed.
- **Cash on Delivery** says *Place order* and waits for Staff to confirm.
- The **delivery fee** is the live Lalamove quote the Customer saw at checkout for their map pin, locked when Staff confirm. Without a quote, Staff enter it by hand.

```mermaid
flowchart TD
  A([Customer checks out]) -->|COD: Place order| P[Placed · stock reserved]
  A -->|GCash / Maya / Bank: Pay| X[Xendit checkout]
  X -->|webhook: paid| PD[Paid · receipt emailed]
  X -->|unpaid by the deadline| XC[Cancelled · expired]
  P -->|not confirmed in 48 h| OD[Overdue on Summary · never auto-cancelled]
  P -->|Staff reject with reason| C1[Cancelled · stock released]
  P -->|Staff confirm with locked fee| CF[Confirmed · pay the rider]
  PD -->|Staff pack| PR[Preparing]
  CF -->|Staff pack| PR
  PR -->|Book Lalamove now, or Lalamove / Grab by hand| DS[Out for delivery]
  DS -->|failed delivery| FD[Failed · stays out for delivery]
  FD -->|re-deliver| DS
  FD -->|Manager cancels after dispatch| C2[Cancelled · refund / restock or write-off]
  DS -->|Staff mark delivered, or Lalamove Completed| DL[Delivered · return window starts]
  DL -->|Customer marks received| RC[Received]
  PD -->|Manager cancels: refund through Xendit| C3[Cancelled · refunded]
```

## Statuses

| Status | Meaning |
|---|---|
| Placed | A COD Order waiting for Staff to confirm and quote the fee |
| Confirmed | COD confirmed; the Customer pays the rider |
| Awaiting payment | An online Order not yet paid on Xendit |
| Paid | Xendit confirmed the payment |
| Preparing | Packed; stock deducted |
| Dispatched / Out for delivery | With the courier |
| Delivered | Delivered; the return window (24 h) starts |
| Received | The Customer confirmed receipt; the return window ends |
| Cancelled | Rejected, expired, cancelled by the Customer, or cancelled by a Manager |
| Returned | A Return completed on the Order |

## Who does what

| Step | Customer | Staff | Manager |
|---|---|---|---|
| Place the Order | yes | never (except a Replacement Order) | |
| Confirm a COD Order with a delivery fee, or reject it | | yes | yes |
| Cancel an unpaid Order | until confirmed | yes | yes |
| Cancel a **paid** Order (refunds it) | can ask | Request approval | yes |
| Cancel after dispatch | | Request approval | yes |
| Pack, dispatch, failed delivery, mark delivered, record COD cash | | yes | yes |
| Mark received | yes | | |

Stock is reserved at checkout, released if the Order is cancelled, and deducted when packed. Stock goes back after a cancelled dispatch only after inspection.
