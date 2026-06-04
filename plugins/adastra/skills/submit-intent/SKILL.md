---
description: Submit a contact intent to Ad Astra Computing. Use when the user wants to send a message to Ad Astra, reach out about consulting, propose a research collaboration, request a demo, or follow up on a product. Walks the user through type, name, email, message, and explicit contact consent, then calls the MCP server.
---

Use the `submit_intent` tool on the `ad-astra` MCP server.

Before calling, confirm with the user:

1. **Intent type.** One of: `consulting_inquiry`, `research_collab`, `press`, `partnership`, `demo_request`, `general`, `product_followup`. If the user has not been explicit, propose the closest match and ask them to confirm.
2. **Name.** Display name the recipient should see.
3. **Email.** A reply address the recipient can use. Confirm this is the address they want to share.
4. **Message.** A short free-text body. Keep it under 4000 characters.
5. **Explicit contact consent.** The server requires `contactConsent: true`. Ask the user to confirm out loud that Ad Astra may contact them at the email they provided. Do not set this flag without that confirmation.

Call `submit_intent` with the confirmed values. The response includes a verifiable receipt and the response channel (a mailto address). Show the user:

- The receipt (so they can keep it for their records).
- The response channel so they know where the email landed.
- The audit ID if returned, so they can reference the submission in any follow-up.

If the server returns an error, surface the error message verbatim. Do not retry without the user's go-ahead.
