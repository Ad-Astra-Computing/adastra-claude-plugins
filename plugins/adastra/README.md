# adastra

Slash commands for the Ad Astra Computing MCP server at `mcp.adastracomputing.com`.

## Commands

| Command | What it does |
| --- | --- |
| `/adastra:products` | Lists Ad Astra products. Optional argument filters by status (`active`, `research`, `future`). |
| `/adastra:org` | Shows the organization profile and the three lab principles. |
| `/adastra:contact` | Lists the available contact channels (mailto addresses). |
| `/adastra:submit-intent` | Walks you through a contact intent (type, name, email, message, consent) and submits it to the MCP server. Returns a verifiable signed receipt. |

## How it works

The plugin ships a `.mcp.json` that wires up the public HTTP MCP server at `https://mcp.adastracomputing.com`. The slash commands are skills that tell Claude which MCP tool to call and how to format the response.

The MCP server is read-mostly. The one write path (`submit_intent`) is rate-limited per hashed IP, requires explicit contact consent, and routes the resulting email through Resend to the right Ad Astra mailbox based on intent type. Each submission returns a signed HMAC receipt so the submitter can later prove what was sent.

## License

Apache License 2.0. See [LICENSE](../../LICENSE) at the repository root.
