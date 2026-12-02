# Conversations

**Sidebar:** Support → Conversations · **URL:** `/conversations?ticket=<id>` · **Module:** Customer Support · **Who:** Staff and Managers

The chat view of [[Tickets]]: one inbox, one conversation at a time.

![Conversations](images/conversations/conversations.png)

## Inbox

- Search by Ticket no., customer, email or Order.
- Tabs: **Mine** and **Unclaimed** for everyone; **All** (including resolved and closed) for Managers.

## A conversation

- The header shows the Customer, the Ticket, who claimed it and the linked Order, with **Claim**, **Put on hold / Take off hold**, Manager actions (**Take ticket**, **Send back**, **Reassign**), **Open ticket**, and a ⋯ menu with **Release** and **Escalate**.
- Three tabs at the bottom:
  - **Reply** — attach a file, write, **Send** (or Ctrl/Cmd+Enter). Only the Claimer can reply. The box clears at once and shows "sending…"; if the server refuses, your text comes back.
  - **Internal note** — staff-only.
  - **AI suggestion** — drafted replies (below).
- Messages arrive live over a WebSocket for that Ticket.
- A resolved or completed Ticket is read-only; the Customer can reopen it on the storefront.

## Drafted replies

Only the Claimer, and only while the Ticket is Open:

1. Choose **Taglish** or **English**, then **Draft a reply**.
2. Use **Edit in reply** (asks before replacing what you typed), **Copy**, **Make shorter** or **Discard**.
3. **Send** asks *Send this draft?* — the Customer will see it as your reply.

Nothing is sent until you press Send, and the accepted draft is logged with your name.
