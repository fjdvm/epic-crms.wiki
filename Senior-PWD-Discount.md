# Senior/PWD Discount

Verified Senior Citizens and Persons with Disability get a discount on one item, up to a limit per period. The default is **5% off, up to ₱125 per week**; Managers change it in [[Commerce Settings]]. Orders already placed keep their rule.

## How a Customer gets verified

1. On the storefront, the Customer uploads a photo of their Senior Citizen or PWD ID and types the ID number.
2. The **ID reader** runs in the background (the Customer never waits). It reads the photo and writes findings and flags. It never approves or declines.
3. A **Manager** reviews the check in [[Approvals]]: confirms the name and expiry read from the photo, looks at the ID reader's flags, then **Approves** or **Declines** with a reason the Customer sees.
4. The Customer is emailed. Approved: the discount applies until the ID expires. Declined: the photo is deleted.

Managers can later **Override** (e.g. correct the expiry) or **Revoke** (the discount stops at once and the Customer is told).

## Privacy rules

- The **ID number is never stored or logged**. The storefront compares the typed number with the one read off the photo and passes only *matched*, *differs* or *unread*.
- The AI model gets only the photo, never the account name or ID number, and is told not to read the number.
- The same ID number on a second account is always blocked (compared by hash).
- Findings are visible only to Staff and Managers.

## On Orders

While a Customer's ID is waiting for review, their Order cannot be confirmed or quoted. Staff see that a Manager reviews the ID. Only Manager-level Roles open, check, approve or decline ID checks.
