# Signing In

CREOMS has no login screen of its own. You sign in once at the **Portal**, and every Bren Raphael's system you are allowed to use opens without asking again.

## How it works

1. Open any CREOMS page. If you have no session, CREOMS shows a brief "signing in" page and sends you to the Portal.
2. Sign in at the Portal (if you are not already).
3. The Portal sends you back to the page you asked for.

Behind the scenes this is an OAuth-style handoff with PKCE: CREOMS keeps only an opaque session handle in a secure cookie and asks the Portal on each request whether you still have access. If an Admin removes a Module, you lose that page on your next click.

## When something goes wrong

| You see | Why | What to do |
|---|---|---|
| **You don't have access to CREOMS** | The Portal has not granted you CREOMS. | Ask an Admin. Use **Try signing in again** once granted. |
| **Sign-in could not be completed** | The sign-in link expired or was used twice. | Try again. |
| **Sign-in is temporarily unavailable** / **CREOMS is temporarily unavailable** | The Portal did not answer. | Wait a moment and use **Try again**. |
| **You don't have access to this page** | You lack the Module for this page. | Ask an Admin to grant it at the Portal. |
| "Your session ended. Signing you in again…" | Your Portal session ended while you worked. | Nothing; CREOMS signs you in again. |

## Switching systems

Click the logo at the top of the sidebar to open **Select Enterprise Module**. It lists only the systems the Portal lets you open: Enterprise Portal, Customer Relation and Ecommerce Ordering Management System (CREOMS), HRMS, POS and IMS.

## Logging out

The card at the bottom of the sidebar shows your name, username, email and Role. **Log out** asks you to confirm: *"You will be signed out of the portal and every system you opened."* Logging out ends the single Portal session, so every system signs you out.

## Desktop only

CREOMS always shows the desktop layout (1280 px wide), on phones too. On a phone the page zooms out to fit; pinch to zoom in.
