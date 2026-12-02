# Instant UI

Every screen must feel instant. This builds on `docs/adr/0002-instant-reads-and-writes.md`.

## Instant navigation

A click on a link, tab, tile or period control reacts at once: show the loading skeleton or the cached page immediately, prefetch the likely next page, and never leave a blank or frozen screen. The page frame stays fixed; inner areas scroll. A thin loading bar runs at the top on every navigation.

## Optimistic by default

For a **reversible** action, update the screen the moment the user confirms and send the change in the background. If the server refuses, roll the screen back and say why in plain words. A Customer message shows "sending…" until confirmed. In code: `hooks/use-optimistic-action.ts`.

Examples: claiming or releasing a Ticket, putting it on hold, escalating, internal notes, Customer notes and tasks, packing, dispatching by hand, marking delivered, dismissing an insight.

## Never optimistic

Anything that moves money, has an outside effect, or that a Manager decides waits for the server and shows a spinner within 100 ms:

- approving a refund, write-off or cancellation after dispatch
- the delivery fee quote and confirming an Order (the Customer is emailed)
- Senior/PWD decisions
- booking Lalamove
- placing an Order and the Customer's Pay now
- settings changes

## Confirm first

A confirm dialog still comes first; the optimistic update starts after the user confirms.

## Targets and tests

React in under **100 ms**, confirm in under **500 ms**. Tests cover the rollback and refusal message for each optimistic action and the immediate loading state for each new page.
