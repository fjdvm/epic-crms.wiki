# Notifications and Live Updates

## The bell

The bell at the top right shows your notifications with an unread count. **Mark all read** clears them; opening one marks it read. New ones also pop up as a short toast. Alerts are copied to the Portal's inbox too.

Examples:

- *X became a Customer*
- a Ticket was raised, a Customer replied, a Ticket was moved to you, escalated or sent back
- an Order was placed, needs a delivery fee, or is overdue to confirm
- a low feedback rating
- a Return was requested
- a Senior/PWD ID was uploaded for review

You only see alerts for the Modules you hold. Ticket alerts go to the Claimer, or to everyone with Customer Support while a Ticket is unclaimed.

## Live updates, without polling

CREOMS never refreshes on a timer, when you return to the tab, or when the window gains focus. Instead:

1. When something happens on the storefront, it signals CREOMS through the API gateway.
2. CREOMS records the new notifications and sends a contentless "something changed" message on a shared WebSocket channel.
3. Every open CREOMS page listens on that socket and refetches what it shows — on connect, on reconnect, and on each message.

Orders, Products and each Ticket conversation have their own live sockets. A 30-second ping keeps the connection open; that is a keepalive, not polling. See [[Background Jobs]] and [[Architecture]].
