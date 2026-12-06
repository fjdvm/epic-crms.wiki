# Delivery

**Sidebar:** Business → Delivery · **URL:** `/delivery`, `/delivery/[id]`, `/delivery/reports` (old `/fulfilment` redirects) · **Module:** Fulfilment · **Who:** Staff and Managers; Reports are Manager-only

Every delivery and where it is now: packing, dispatching, the courier, and proof of delivery.

![Delivery list](images/delivery/delivery-list.png)

## The list and the board

- Tabs: All active, To ship, To receive, Failed, Completed, Cancelled, Returns, All. Nothing on Delivery is To pay.
- Columns: Order, Customer, Items, Courier, Rider, Status, Updated. The status pill is the button for the next move.
- **Card view** groups deliveries into To ship → To receive → Completed, with the next move on each card (To ship shows To pack or Packed).

![Delivery card view](images/delivery/delivery-board.png)

## The moves

| Move | What happens | Instant? |
|---|---|---|
| **Print packing slip** | Branded PDF for the packer (no payment details) | — |
| **Pack order** | Records you as packer and deducts the stock | Yes — updates at once, rolls back if refused |
| **Mark as dispatched → Book Lalamove now** | The storefront books Lalamove from the Customer's checkout pin, at the quote locked at checkout | **No** — waits for Lalamove |
| **Mark as dispatched → I booked it myself** | Choose Lalamove or Grab, optionally paste the booking share link, rider name, contact and plate | Yes |
| **Mark as delivered** | Manual bookings only: paste the courier's delivery page link (Lalamove or Grab) as the proof; no photo. For COD, enter the payment collected. A feedback request goes to the Customer two days later. Hidden while Lalamove's own booking is out ("Lalamove marks it delivered"). | Yes |
| **Record cash collected** | For COD after Lalamove completes: confirm the cash taken from the rider | No |

A Lalamove booking that Lalamove reports **Completed marks the Order delivered by itself**, with Lalamove's proof of delivery. For COD, Staff then record the cash collected.

## A delivery's page

![Delivery detail](images/delivery/delivery-detail.png)

- **Map:** while a Lalamove rider is on the way, Lalamove's own live tracking page is shown. Otherwise CREOMS draws its own map with the Shop (pickup), the Customer (drop-off) and the Rider, joined by the road route. Manual bookings have no live position.
- **Progress:** Packed, Lalamove booked, Rider assigned, Out for delivery, Picked up by the rider, Delivered — each with who and when.
- **Courier:** Lalamove's own status (e.g. *Finding a rider*, *Rider on the way*, *Picked up*, *Delivered by Lalamove*), the rider, distance and price, and **Open the courier's tracking page**. Lalamove details are read when the page opens and whenever a live update arrives; nothing polls.
- **Proof of delivery:** when it was delivered, with Lalamove's delivery record (and its photo) or the courier's delivery page Staff gave. Orders delivered before 6 Dec 2026 keep their Staff photo.
- **Cash on Delivery:** what to collect, and **Record cash collected**.

## Failed deliveries

From a dispatched Order, open **Failed delivery** (`/orders/[id]/failed-delivery`):

1. Choose the reason: *Customer not home*, *Wrong or incomplete address*, *Refused to pay COD*, *Refused the item*, *Damaged in transit*.
2. Choose what to do: **Re-deliver** or **Cancel the order** (a Manager approves the cancellation separately).
3. Write a message to the Customer → **Save and send message**. The Order stays dispatched.
4. Then: **Re-deliver…** (new courier and link), **Back to stock…**, or **Write off…** (Managers; Staff see **Request approval…**).

A *Delivery history* card shows earlier failed deliveries and refused COD for the Customer, which feed the COD flags.

### When Lalamove cannot deliver (6 Dec 2026)

If the Lalamove rider picks up the Order but cannot reach the recipient, Lalamove reports it and the Order moves to **Failed** by itself (reason *Recipient unreachable*, reported by Lalamove). Then:

- CREOMS opens one **Delivery Issue Ticket** for the Customer (high priority, unclaimed) and alerts everyone holding Fulfilment and every Manager-level person, once, by bell and email.
- The Customer chooses on their order page:
  - **Request refund**: a cancellation after dispatch that a Manager approves in Approvals. Xendit refunds the items; the delivery fee is kept.
  - **Ask to redeliver**: through the Ticket.
- To redeliver, a Manager presses **Send redelivery fee…** on the failed delivery page, after ticking that the goods are still good to send (Staff see **Request approval…**). The storefront gets a fresh Lalamove quote and emails the Customer a Xendit pay link, valid for 24 hours. It waits for the server.
- When Xendit reports the fee paid, the team is told the Order is ready. Staff or a Manager press **Book Lalamove now**, and the shop pays any difference from the fee paid. If it fails again, the same steps repeat.

The Customer is emailed on Lalamove's own events only, never on a timer: a rider accepted (with the rider's details), picked up, finding a new rider, could not deliver, and delivered (with Lalamove's proof).

## Delivery reports (Managers)

![Delivery reports](images/delivery/delivery-reports.png)

Placed → dispatched and Dispatched → delivered times, cancellation rate and return rate for the chosen period. Replacement Orders and cancelled Returns are not counted.
