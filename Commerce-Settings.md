# Commerce Settings

**Sidebar:** Manage → Settings · **URL:** `/management/commerce-settings` · **Module:** Management · **Who:** Manager-level only

Shop rules for delivery, payment, the Senior/PWD discount, service levels and automatic checks. Every save asks you to confirm, waits for the server ("Saving…") and is recorded in the audit log.

![Commerce Settings](images/settings/commerce-settings.png)

## Orders

| Setting | Meaning | Limits |
|---|---|---|
| **Free delivery threshold** (₱) | A Delivery Order whose subtotal after discounts is over this amount ships free. Orders already placed keep their rule. | Up to ₱1,000,000 |
| **Payment window** (hours) | How long a Customer has to pay an Online-payment Order. Orders already confirmed keep their deadline. | 1–336 |

## Discounts and tickets

| Setting | Meaning | Default |
|---|---|---|
| **Senior/PWD discount** | Discount (percentage or pesos) off one item for a verified Senior Citizen or PWD, up to a limit per day, week or month. Orders already placed keep their rule. | 5% up to ₱125 per week |
| **Service levels** | First reply and Resolve targets for Tickets, in hours (1–8760; Resolve cannot be shorter than First reply). Applies to Tickets opened from now on. The clock stops while a Ticket is on hold or waiting on the Customer. | 24 h / 72 h |

## Automatic checks

*Simple rules that run every time. They flag things for staff; they never cancel, reject or steer a customer on their own.*

- **Cash on delivery flags** (shown when confirming an Order): first order; first order over ₱ amount; past refused deliveries.
- **Returns:** flag a Customer with N+ returns in D days; flag a photo already used on another Return.
- **Senior/PWD IDs:** block the same ID number on a second account (always on).
- **Dashboard alerts:** returns on one product N+ in D days; unresolved failed deliveries N+; Orders not confirmed within H hours; Tickets breaching the Service level.

## Not here

Payment accounts and payment-method switches are hidden (owner's decision, 1 Dec 2026): online Orders pay on Xendit's page, so nothing a Customer sees reads them. There are **no AI settings**: AI limits are fixed in code.
