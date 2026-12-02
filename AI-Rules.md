# AI Rules

## The rule

**AI never acts on its own.** Anything sent to a Customer, or that changes an Order, Ticket or payment, needs a person. Every accepted AI suggestion is logged with that person's name.

AI features have **fixed defaults**: their numbers, caps and lists are fixed in code. There are no Admin AI settings and no kill switch. Admin uses AI features as a Manager does.

## Where AI helps (a person decides)

| Feature | Where | What the AI does |
|---|---|---|
| AI insights | Overview | Morning review; suggestion cards with evidence |
| Unusual activity | AI insights | Explains rule-based alerts |
| Complaint themes | AI insights | Groups repeated complaints |
| Copilot | Every page | Answers questions from shop data; 40 per person per day; cannot change anything |
| Feedback sentiment | Overview | Labels feedback sentiment and top products |
| Ticket summary | Ticket page | Summarises the conversation |
| Category & Priority | Ticket page | Suggests; you Accept or Change |
| Drafted replies | Conversations | Drafts; you edit and Send |
| Return flag explanation | Return page | Explains a flag |

Personal details (emails, numbers) are masked before text is sent, and *What the AI saw* shows exactly what was sent.

## The three exceptions

The owner authorised three AI features that act without a person in the moment, each with strict limits.

### 1. Order assistant (storefront)
Answers a signed-in Customer about their own Orders and the shop. Read-only; own data only; no promises about refunds, discounts or replacements (those become a Ticket). The Customer approves the handoff summary before it reaches the team. See [[Order Assistant]].

### 2. Proof reader
Reads a **refund proof** (uploaded by staff when a refund is sent by hand) in the background, so findings are ready when someone opens it.
- Only extracts details, compares them with the Order's facts and writes findings.
- Never approves or rejects a refund, changes a status, or sends anything to a Customer.
- If it fails or times out, the proof is kept and shows *Needs Review*.
- One result per saved proof (retries never run twice).
- The model gets only the image and the minimum comparison facts.
- Matching details are supporting evidence only, not proof of payment.

(It also read Customer payment proofs until those were retired on 30 Nov 2026.)

### 3. ID reader
Reads an uploaded **Senior/PWD ID photo** in the background, so a Manager has the anomalies ready. It flags: unreadable, not an ID, possibly edited, name not matching the account, expired, a different ID type, the typed number differing from the photo, a photo like one from another account. It never approves or declines, never stores the ID number, and gets only the photo. See [[Senior PWD Discount]].

## Models

Text features try **Groq** first and fall back to **Google Gemini**; vision (Proof reader, ID reader) uses Gemini. Each call is a single bounded attempt with a timeout and validated output. See [[Integrations]].
