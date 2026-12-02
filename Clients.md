# Clients

**Sidebar:** Business → Clients · **URL:** `/customer-profiles` · **Module:** Customer Profiles · **Who:** Staff and Managers

One profile per Customer, matched by email or phone at checkout.

![Clients list](images/clients/clients.png)

## The list

- **Search** by name, email or contact number.
- **Stage tabs** with counts: All, New, First order, Repeat, At risk, Lost.
  - New = no order · First order = 1 · Repeat = 2+ · At risk = no order in 60 days · Lost = no order in 120 days.
- Columns: Customer, Contact, Stage, Orders, Total spent, Last order (sortable, except Stage).
- Only **verified Customers** are listed. Leads (unverified sign-ups) are counted on the Summary only.

## A Customer's profile

![Client profile](images/clients/client-profile.png)

- Header: name, Stage badge, *Customer since*, contact details.
- Cards: **Total spent**, **Average order**, **Last order**, **Feedback given**, plus an *Open Tasks* strip.
- **Activity timeline** on the right: Orders placed, feedback left, returns and more.

| Tab | What it shows |
|---|---|
| **Orders** | Order history (read-only here); search and filter; each row opens the Order. |
| **Returns** | The Customer's Returns (needs the Returns Module). |
| **Cart** | What is in their cart right now, with the cart total. |
| **Feedback** | Their ratings and comments (read-only). |
| **Notes & tasks** | Staff-only notes and follow-up tasks. |
| **Details** | Names, email, contact number, addresses and the default address. |

## Notes

Notes are **only visible to staff**, never to the Customer.

1. Type in **Add a note…** (up to 2,000 characters).
2. **Save note** → confirm *Save this Customer note?*
3. The note appears at once as "saving…" and settles when the server confirms.

Notes are permanent: they cannot be edited or deleted.

## Tasks

1. Enter a description (up to 200 characters) and a due date → **Add task** → confirm. The task is yours.
2. On a task: **Mark done**, **Change due date** or **Reopen**. You can do this on your own tasks; Managers can on anyone's.
3. **Reassign** to someone else is Manager-only.

All task actions confirm first and then update at once.

## Senior/PWD

The ID-check pages that used to live under Clients now open in [[Approvals]] (`?type=id-check`). See [[Senior PWD Discount]].
