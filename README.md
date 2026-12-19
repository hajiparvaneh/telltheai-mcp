<p align="center">
  <a href="https://telltheai.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/wordmark-dark.svg">
      <img src="assets/wordmark-light.svg" alt="TellTheAI" width="340">
    </picture>
  </a>
</p>

<p align="center"><img src="assets/echo-hello.svg" alt="Echo, the TellTheAI parrot" width="44" align="absmiddle"> <b>Get found by AI.</b> A free business directory your AI assistant can search.</p>

<p align="center">
  <a href="https://telltheai.com/api/health"><img alt="Server status" src="https://img.shields.io/website?url=https%3A%2F%2Ftelltheai.com%2Fapi%2Fhealth&label=server&up_message=healthy&up_color=16a34a&down_message=down&down_color=dc2626&style=flat-square"></a>
  <a href="https://claude.ai/directory/connectors/telltheai"><img alt="Claude: Community connector" src="https://img.shields.io/badge/Claude-Community_connector-D97757?style=flat-square&logo=claude&logoColor=white"></a>
  <a href="https://glama.ai/mcp/connectors/com.telltheai/telltheai"><img alt="TellTheAI MCP connector on Glama" src="https://glama.ai/mcp/connectors/com.telltheai/telltheai/badges/score.svg" height="20"></a>
  <a href="docs/mcp-api.md"><img alt="MCP: Streamable HTTP" src="https://img.shields.io/badge/MCP-Streamable_HTTP-1D4ED8?style=flat-square"></a>
  <a href="docs/how-ranking-works.md"><img alt="Results: organic only" src="https://img.shields.io/badge/results-organic_only-1D4ED8?style=flat-square"></a>
  <a href="#connect-it"><img alt="Search: no account needed" src="https://img.shields.io/badge/search-no_account_needed-1D4ED8?style=flat-square"></a>
  <a href="LICENSE"><img alt="Docs license: CC BY 4.0" src="https://img.shields.io/badge/docs-CC_BY_4.0-0F172A?style=flat-square"></a>
</p>

# TellTheAI MCP server

Search a directory of businesses (restaurants, shops, local services and online offers) from your AI assistant. Ask for what you need, with a city, a budget or "open now", and get matching listings with the address, opening hours and a link to each business.

- **Endpoint:** `https://telltheai.com/mcp` (MCP Streamable HTTP)
- **No account needed to search.** Search is free and anonymous.
- **Organic results only.** Results are ranked by relevance. Nobody can pay to appear in them or to rank higher. See [how ranking works](docs/how-ranking-works.md).
- **Website:** [telltheai.com](https://telltheai.com) · **Developers:** [telltheai.com/developers](https://telltheai.com/developers)

> The directory is young. It starts with restaurants, and cities without listings return no results. Call `list_coverage` to see which cities and categories have listings.

## List your product with Claude Code, Codex, or Gemini CLI

The [TellTheAI listing skill](skills/telltheai-listing/SKILL.md) prepares a free listing from public product details and gives you a private review link. Your agent can run it with one HTTP request and no MCP connector.

Copy the skill file to the matching path in your product’s project.

| Agent | Project path |
|---|---|
| Claude Code | `.claude/skills/telltheai-listing/SKILL.md` |
| Codex or Gemini CLI | `.agents/skills/telltheai-listing/SKILL.md` |

> Prepare a free TellTheAI listing for my product. Use my public product URL and give me the review link.

Open the link to sign in, check your draft, and submit it for review. See the [launch guide](https://telltheai.com/launch#draft-api) for the HTTP example.

## Help your users get listed right after launch

Building a starter kit, a launch checklist, or a marketing skill? Give your users a **“List my product”** step. Their agent prepares a free TellTheAI listing and gives them a link to review it. The [launch guide](https://telltheai.com/launch#draft-api) shows how to do it with one HTTP request.

**Built it? Show us.** [Open an integration PR](CONTRIBUTING.md#share-an-integration) with your project link, two sentences about how it works, and how you tested it. If you’d like credit, we’ll list your project on the [partner page](PARTNERS.md) once we’ve reviewed the integration.

Want to add TellTheAI to your launch workflow? [Email info@telltheai.com](mailto:info@telltheai.com).

## Connect it

### Claude (claude.ai, desktop, mobile)

Add TellTheAI from the [Claude connector directory](https://claude.ai/directory/connectors/telltheai), or add a custom connector with the URL `https://telltheai.com/mcp`.

### Claude Code

```bash
claude mcp add --transport http telltheai https://telltheai.com/mcp
```

### ChatGPT

Settings → Apps & Connectors → add TellTheAI, or create a connector with the URL `https://telltheai.com/mcp` (authentication: OAuth; searching works without signing in).

### Cursor

`~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "telltheai": { "url": "https://telltheai.com/mcp" }
  }
}
```

### VS Code (GitHub Copilot)

`.vscode/mcp.json`:

```json
{
  "servers": {
    "telltheai": { "type": "http", "url": "https://telltheai.com/mcp" }
  }
}
```

### Gemini CLI

`~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "telltheai": { "httpUrl": "https://telltheai.com/mcp" }
  }
}
```

### Any other MCP client

Most clients only need the URL. See [examples/mcp.json](examples/mcp.json). To try it by hand, use the MCP Inspector:

```bash
npx @modelcontextprotocol/inspector
```

## Tools

| Tool | What it does | Account |
|---|---|---|
| `search` | Finds listings by what the person needs, with optional city, highest price, category and "open now". | No |
| `get_listing` | Details of one result (address, hours, booking link) for follow-up questions. | No |
| `list_coverage` | How many listings each category and city has. Counts only. | No |
| `submission_status` | What happened to a listing prepared with `submit_listing`. | No |
| `submit_listing` | A business adds a free listing. It is reviewed before it appears. | Business account (OAuth) |
| `list_my_listings` | A business's own listings and their status. | Business account (OAuth) |
| `get_my_stats` | A business's views and clicks of the last 30 days, by assistant. | Business account (OAuth) |

Full reference with inputs, outputs, sign-in and rate limits: [docs/mcp-api.md](docs/mcp-api.md).

## Example prompts

- "Find an Italian restaurant in Berlin that is open now."
- "Asian noodle places in Berlin under €15."
- "What cities does TellTheAI have listings for?"
- "Add my café to TellTheAI." (for business owners)

## Privacy

The public tools receive only what the assistant sends for the search (such as the words, city and price), never who is asking. TellTheAI stores no personal data about people who search and does no per-person tracking. Client IP addresses are kept in memory only for rate limiting and are never stored or logged. Full policy: [telltheai.com/privacy](https://telltheai.com/privacy).

## For businesses

Listing a business is free, on [telltheai.com](https://telltheai.com) or from your own assistant with `submit_listing`. Every new or changed listing is moderated before it appears.

## Support

- Questions about the tool or a bug: [open an issue](../../issues).
- A listing that is wrong, or that you own: use "Report or claim this listing" on its page.
- Everything else: [telltheai.com/support](https://telltheai.com/support).

## About this repository

This repository holds the public documentation and client setup for the TellTheAI MCP server. The server itself is run by TellTheAI at `https://telltheai.com/mcp`; its source is not in this repository.

Documentation is licensed under [CC BY 4.0](LICENSE).
