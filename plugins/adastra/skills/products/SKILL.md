---
description: List the products Ad Astra Computing builds. Use when the user asks what Ad Astra makes, what products it has, or what's in its catalog. Optional argument filters by status (active, research, future).
---

Call the `list_products` tool on the `ad-astra` MCP server.

If the user's message contains "$ARGUMENTS" and the value looks like a status filter (active, research, or future), pass it as the `status` argument. Otherwise call with no arguments to list everything.

Present the result as a short list grouped by status. For each product, show: name, status, one-sentence description, and the URL if present. Do not invent fields the server did not return.
