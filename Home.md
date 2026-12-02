# CREOMS — Customer Relation and Ecommerce Ordering Management System

CREOMS is the staff back office for **Bren Raphael's Ube Jam & Halaya**. Customers shop on the online storefront; the shop team uses CREOMS to see who those customers are, work their Orders from confirmation to delivery, handle payments, refunds and returns, answer support Tickets, and get AI-assisted insight into how the business is doing.

![Summary dashboard](images/summary/summary-manager.png)

## Where CREOMS sits

```mermaid
flowchart LR
  Customer((Customer)) -->|shops, pays, asks| Storefront[Online storefront]
  Staff((Shop team)) -->|signs in| Portal[Enterprise Portal]
  Portal -->|single sign-on, Modules| CREOMS
  CREOMS -->|internal API: order moves, refunds, Lalamove| Storefront
  Storefront -->|payments, refunds| Xendit
  Storefront -->|bookings, quotes| Lalamove
  IMS[Inventory system] -->|stock push| CREOMS
  CREOMS -->|online sales feed| POS[Point of sale]
  CREOMS -->|audit events, emails, live sockets| Gateway[API gateway]
  CREOMS -.->|reads| DB[(Shop database)]
```

- **Portal** — the one sign-in for every Bren Raphael's system. It decides who may open CREOMS and which Modules (areas) they hold.
- **Storefront** — where Customers sign up, order, pay through Xendit and ask the Order assistant. It owns the shop data; CREOMS reads it and asks the storefront to make changes.
- **IMS** — the inventory system. It is the only source of stock counts.
- **POS** — the point of sale, which reads CREOMS's online sales figures.

## Start here

| I am… | Read |
|---|---|
| **Staff / Employee** | [[Signing In]] → [[Roles and Permissions]] → [[Summary Dashboard]] → [[Orders]] → [[Delivery]] → [[Tickets]] |
| **Manager** (CREOMS Manager, General Manager, CEO, VP, Admin) | Everything above, plus [[Approvals]], [[Commerce Settings]], [[Transactions]] and [[Returns]] |
| **Developer** | [[Architecture]] → [[Development Setup]] → [[Integrations]] → [[Database]] → [[Testing]] → [[Deployment]] |

## What's in this wiki

- **Getting started:** [[Glossary]], [[Roles and Permissions]], [[Signing In]]
- **User guide:** one page per screen in the sidebar — Overview, Business, Support and Manage
- **Business rules:** [[Order Lifecycle]], [[Refunds]], [[Returns Policy]], [[Senior PWD Discount]], [[AI Rules]], [[Audit Trail]]
- **Technical:** architecture, integrations, database, API, background jobs, testing and deployment
- **History:** [[Decisions Log]] — the owner's decisions that shape the rules

> Screenshots were taken from a development copy of CREOMS. Customer names, emails, phone numbers, addresses and maps are replaced or blurred.
