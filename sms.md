## SMS notifications for Krishi Mitra

### Recipient matching

- When a farmer lists an available crop, notify only opted-in traders whose selected crop **and** selected state both match the listing.
- When a trader searches for or requests a crop in a selected state, notify only opted-in farmers who have that crop available in that state.
- Recheck consent and preferences immediately before each notification. Do not send duplicate alerts for the same recipient and listing/request.

### Alert details

Each alert must include the crop name, quantity, price, and state, plus instructions or a link to sign in, view the offer/request, and respond. Do not include sensitive account information.

Example:

> [SIMULATED — NOT SENT] Krishi Mitra: Wheat, 20 quintals at ₹2,400/quintal, available in Punjab. Sign in to view the offer and respond: <app link>

### Opt-in and data protection

- SMS alerts are off until a user explicitly opts in. Let users opt in or out and manage their phone number in account settings; apply changes before the next alert.
- Send alerts only to users with a valid phone number and explicit consent. Provide a way to update or remove the number and stop alerts.
- Store phone numbers and notification preferences in protected server-side storage. Limit access to authorized notification processing, encrypt data in transit and at rest, and do not expose phone numbers in client code or logs.

### Demo and provider configuration

- Default to a demo adapter that displays or records alerts with a clear **SIMULATED — NOT SENT** label. Simulation must not contact an SMS network.
- Send real texts only when an SMS provider is explicitly configured. Keep provider credentials in server-side secret storage; never place them in client code or this document. If no provider is configured, remain in simulation mode.
- Clearly show whether each alert was simulated or sent, and record outcomes without logging full phone numbers or message contents.
