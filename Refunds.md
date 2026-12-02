# Refunds

Every refund goes through **Xendit** once a **Manager** approves it, is recorded once in the storefront, and is listed on [[Transactions]]. Refunds are **never optimistic**: they always wait for the server.

## When a refund happens

1. **A paid Order is cancelled** (before or after dispatch). Staff request approval; a Manager cancels directly or approves, and the refund is named after that Manager.
2. **A Return is refunded.** A Manager uses **Refund through Xendit** on the Return.

## Where the money goes

| Original payment | How Xendit refunds |
|---|---|
| GCash or Maya | Refunded against the original Xendit invoice |
| Bank transfer | Paid out by Xendit to the account the Customer gives |
| Cash on Delivery (Return) | Paid out by Xendit to the account the Customer gives |

If no account is saved, the Customer is emailed a link to add one; the refund shows *Waiting for the Customer's account*. Xendit's webhook settles it.

## When Xendit can't send it

On [[Transactions]], a Manager can:

- **Check with Xendit** — read the current status (never sends twice);
- **Retry** — send a refused refund again;
- **Record sent by hand** — record a manual transfer, with a screenshot and reference.

The Return page has **no hand refund**; manual refunds are recorded only on Transactions (owner's decision, 2 Dec 2026).

## Refund proofs and the Proof reader

When a Manager records a refund sent by hand, the **Proof reader** reads the uploaded screenshot in the background and compares it with the Order's facts, so the findings are ready when someone opens it. It only writes findings; it never approves, rejects or changes anything, and matching details are not proof. See [[AI Rules]].
