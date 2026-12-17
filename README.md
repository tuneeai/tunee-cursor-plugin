# Tunee for Cursor

Create songs, images, videos, speech and sound effects with [Tunee](https://www.tunee.ai) from the Cursor agent. Results are saved by project in your Tunee account.

## What it includes

| Component | What it does |
|---|---|
| MCP server `tunee` | Tunee's remote MCP server at `https://mcp.tunee.ai/mcp`: account and credits, model catalogs, projects, uploads, generation and results |
| Skill `tunee` | Order of work, credit confirmation before any paid generation, and how to handle errors |

## Setup

1. Generate an API key at <https://www.tunee.ai/home/mcp>. It starts with `sk-tunee-`.
2. Install **Tunee** from the Cursor Marketplace.
3. Open **Plugins → Configure** for Tunee and paste the key into **Tunee MCP API key** (only the key, without `Bearer`).
4. Ask the agent, for example: "How many Tunee credits do I have left?"

The key is sent only to Tunee's MCP server, in the `Authorization: Bearer` header. If the key is deleted in Tunee, calls fail as unauthorized: generate a new key and update it in **Configure**.

## Troubleshooting

- `HTTP 404: Invalid OAuth error response` on the `tunee` server: the API key is missing or not valid. Check it in **Configure**, then reload the server. Tunee does not use OAuth sign-in.

## Billing

Generations are billed to the credits of the Tunee account that owns the key. The included skill tells the agent to show the credit price from a free draft and wait for your confirmation before any paid generation.

## Manual setup without the plugin

Add this to `~/.cursor/mcp.json` and set the `TUNEE_API_KEY` environment variable:

```json
{
  "mcpServers": {
    "tunee": {
      "url": "https://mcp.tunee.ai/mcp",
      "headers": { "Authorization": "Bearer ${env:TUNEE_API_KEY}" }
    }
  }
}
```

## Support

Report problems with the `request_id` shown at the end of the error message, through <https://www.tunee.ai>.

## Privacy and terms

- [Privacy Policy](https://www.tunee.ai/privacy-policy)
- [Terms of Service](https://www.tunee.ai/terms-of-service)

## License

[MIT](LICENSE). It covers the files in this repository, not the Tunee service.
