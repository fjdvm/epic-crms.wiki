# AI Insights

**Sidebar:** Overview → AI insights · **URL:** `/dashboard/ai-insights` · **Module:** Overview · **Who:** Staff and Managers (Staff since 30 Nov 2026)

AI insights is a morning review of the shop's data. It suggests what to look at; **it never changes an Order, stock or a Customer.**

![AI insights](images/ai-insights/ai-insights.png)

## How it is made

- A job runs **every morning at 6:00 am** (Philippine time) and stores the results. Opening the page never calls the AI.
- The page says when it was last updated.
- Content is limited to the Modules you hold. A tile for a Module you don't hold shows "—" and *Not in your Modules*.
- With fewer than about **30 Orders** in the period, the brief says *Not enough data* and no insight cards appear. That is deliberate: below that, patterns would be guesses.

## On the page

- **Period:** *Last 7 days* or *Last 30 days*. **Export PDF** downloads the page as a branded PDF.
- **This week in brief:** a short summary, with *See what this is based on*.
- **Stat row:** Orders, Late or failed, Returns & damage, Open tickets, Average rating.
- **Where it's happening** (Orders Module): a map by area. Layers: Orders, Late or failed, Returns & damage, Complaints, Free-delivery reach. Views: *Metro Manila · delivery areas* or *Philippines*. It shows areas, never exact Customer locations. Beside it: **Top areas** and **Top products**.
- **Insights to look at:** category tabs (All, Stock, Payments, Support, Returns, Delivery, Feedback). Each card has a priority (High / Watch / Info), what it is based on, *Why and what to do* with a confidence badge, and three buttons:
  - **See evidence** — opens the records behind the card, how the AI got there, a suggested next step and *Was this useful?* (**Helpful** / **Not helpful**).
  - an action link to the page where you would act;
  - **Dismiss for me** — hides it for you only.
- **Unusual activity:** simple rules that spot things worth a look (for example, several Returns of one product, or unresolved failed deliveries). Each card has an AI-written *Why* and *What to do*, marked "check before acting". **Dismiss** hides it.

Dismiss and Helpful update at once; if the server refuses, they roll back and say why.

## Feedback

Customer feedback lives here as the **Feedback** category (the old `/feedback` link redirects). Everyone holding Overview can read it. Replying to Customers and publishing or hiding reviews stay Manager actions.

## Complaint themes

**URL:** `/dashboard/ai-insights/complaint-themes`

![Complaint themes](images/ai-insights/complaint-themes.png)

The AI groups the period's Tickets, Returns and Feedback into repeated problems when you open the page (not on a timer). Pick *Last 7 days*, *Last 30 days*, *This year* or *All time*; **Refresh** makes them again. Each theme shows how many mentions it has and links to the Tickets, Returns and Feedback behind it. *What the AI saw* shows exactly the text that was sent (emails and numbers masked).

## Copilot

The purple ✦ button at the bottom-right of every page opens **Copilot**, an AI advisor that answers questions from your shop's data.

- It is **advice only**: it cannot change anything or message a Customer.
- Starter questions: *Best product right now*, *What should I do next?*, *Customers who stopped buying*, *Stock running low*, *Late orders*.
- Limit: **40 questions per person per day** ("N questions left today").
- It sees only the Modules you hold, and personal details are masked.

See [[AI Rules]] for what AI may and may not do.
