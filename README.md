<p align="center">
  <img src=".github/anitilo-logo.png" alt="Anitilo" width="96" height="96">
</p>

<h1 align="center">Anitilo MCP server</h1>

<p align="center">
  Set up and run the AI support and sales agent on your website from Claude, ChatGPT, Cursor, or any MCP client.
</p>

<p align="center">
  <a href="https://anitilo.ai/ai-apps">Docs</a> |
  <a href="https://claude.ai/directory/anitilo">Claude directory</a> |
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=ai.anitilo/anitilo">MCP Registry</a> |
  <a href="https://anitilo.ai">anitilo.ai</a>
</p>

[Anitilo](https://anitilo.ai) puts an AI agent on a business website that answers visitors from the business's own
pages, PDFs, documents, and Q&A pairs, in the visitor's language. When those don't cover a question, the agent says
so and saves the question for review instead of guessing.

This server lets your AI app do the work you would otherwise do in the Anitilo dashboard: build the agent from your
website, test its answers, fill the gaps it couldn't answer, and read conversations and leads.

```
https://api.anitilo.ai/mcp
```

It is a hosted remote server (Streamable HTTP, OAuth 2.1 with dynamic client registration). There is nothing to
install or run, and no API key: you sign in to Anitilo in a window your app opens. The server's code is not in this
repository; this repository holds the setup instructions and the manifests directories read.

## Connect

### Claude

Open [Anitilo in Claude's connector directory](https://claude.ai/directory/anitilo) and choose Connect. Sign in to
Anitilo or create an account, then pick the Business and the access. On a Team or Enterprise plan, an owner turns on
Anitilo once in the organization's connector settings and each person connects their own.

### ChatGPT

1. In ChatGPT on the web, open Settings, then Apps & Connectors, then Advanced settings, and turn on Developer mode.
2. Choose Create, name it Anitilo, paste `https://api.anitilo.ai/mcp`, and keep OAuth as the authentication.
3. Sign in to Anitilo or create an account when it asks, then turn Anitilo on in a chat from the + menu.

### Cursor

[Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=anitilo&config=eyJ1cmwiOiJodHRwczovL2FwaS5hbml0aWxvLmFpL21jcCJ9),
then choose Connect next to anitilo in Cursor's MCP settings and sign in. Or add it to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "anitilo": { "url": "https://api.anitilo.ai/mcp" }
  }
}
```

### VS Code

[Add to VS Code](vscode:mcp/install?%7B%22name%22%3A%22anitilo%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.anitilo.ai%2Fmcp%22%7D),
then start the anitilo server when VS Code offers it and sign in.

### Claude Code

```bash
claude mcp add --transport http anitilo https://api.anitilo.ai/mcp
```

Then run `/mcp`, choose anitilo, and Authenticate.

### Codex

```bash
codex mcp add anitilo --url https://api.anitilo.ai/mcp
```

If the sign-in page doesn't open on its own, run `codex mcp login anitilo`.

### Gemini CLI

```bash
gemini extensions install https://github.com/anitilo/anitilo-mcp
```

### Other apps

Any app that supports remote MCP servers with sign-in works. Add `https://api.anitilo.ai/mcp` as a remote, HTTP, or
streamable HTTP server and sign in when the app asks.

## What to ask

- Set up Anitilo for my website example.com and give me the code to install it.
- How did my Agents do this week compared with last week?
- Which questions could my Agent not answer this month, and what should I add so it can?
- Read the last ten conversations and tell me what visitors were confused about.
- Add a Q&A to my support Agent: we ship to Canada in 5 to 7 business days.
- Show me this week's new leads and mark the ones I already called as contacted.

## Tools

The server has 86 tools. The main groups:

- **Setup:** read a website, draft and create an Agent, import the site's pages, test answers, and get the install
  code and chat widget.
- **Knowledge:** add and edit Data Sources, correct an answer, draft Q&A pairs, and refresh imported pages.
- **Review:** unanswered questions, insights, analytics, and conversation search.
- **Conversations:** take over a live chat, reply as the team, and hand it back to the Agent.
- **Leads and contacts:** list leads, update their status, and look up contacts.
- **Actions:** read-only lookups from a Shopify store or another MCP server, such as order status.
- **Channels and team:** email and Telegram channels, team members, and billing.

Tools that change something carry MCP annotations, so your app can ask before it runs them.

## Access and security

- **Read only, or changes.** You choose when you connect. Only owners and admins can let an app make changes.
- **It acts as you,** in the one Business you pick, with your role. It sees what you see in the dashboard.
- **Disconnect any time** from Settings, under Integrations, in the dashboard. Leaving a team or changing your
  password disconnects your apps too.

## Pricing

MCP access is included on every plan, including Free, which has 100 agent replies a month with no card. See
[anitilo.ai/pricing](https://anitilo.ai/pricing).

## Support

Email [help@anitilo.ai](mailto:help@anitilo.ai) or open an issue in this repository.
[Privacy policy](https://anitilo.ai/privacy) | [Terms](https://anitilo.ai/terms)
