# Namova MCP connector

Ask Claude or ChatGPT who AI recommends instead of your business, and what to fix.

<!-- Demo GIF goes here: see docs/demo-gif-TODO.md -->

Connect your [Namova](https://namova.ai) account to Claude, ChatGPT or any app that supports remote MCP servers, and ask about your AI search visibility in plain words.

Namova asks AI apps like ChatGPT, Claude, Perplexity, Gemini and Grok, through their APIs, the kind of questions your customers might ask. It shows how often your business is mentioned (as a range), who gets named instead, the websites the AI used, and what to fix.

This repository holds documentation only. The Namova service itself is not open source.

## Server

| | |
|---|---|
| URL | `https://namova.ai/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth 2.1 with PKCE (S256). Supports Dynamic Client Registration and Client ID Metadata Documents |
| Access | Read only. The connector never changes anything in your account |

## What you need

A Namova account on the Pro plan or above, or a done-for-you plan. Sign up at [app.namova.ai](https://app.namova.ai/signin).

## Add it to Claude

1. In Claude, open **Settings**, then **Connectors**, then **Add custom connector**.
2. Paste `https://namova.ai/mcp` and choose **Add**.
3. Choose **Connect**. A Namova sign-in page opens. Sign in with your Namova email.
4. Ask a question from the list below.

## Add it to other apps

Any client that supports remote MCP servers with OAuth can use the same URL. In tools that read an `mcp.json` file:

```json
{
  "mcpServers": {
    "namova": {
      "url": "https://namova.ai/mcp"
    }
  }
}
```

## Tools

| Tool | What it returns |
|---|---|
| `list_brands` | The brands in your Namova account |
| `get_mentions` | How often AI apps mention your brand, per AI app, as a range |
| `get_competitors` | The businesses AI apps name instead of yours, and the websites they relied on |
| `get_fixes` | Your fixes and their status, including the ones waiting for your approval |
| `get_analytics` | Your uploaded ad and call tracking figures |
| `get_latest_report` | Your latest monthly report: the month, the date it was made and where to open it |

## Things to ask

- "Is ChatGPT mentioning us more than last month?"
- "Who does AI recommend instead of us?"
- "What fixes are waiting for my approval?"
- "Show my ad and call tracking totals next to the AI mention figures."
- "Is my latest monthly report ready?"

## Good to know

- Results come from AI apps asked through their APIs. Answers in the consumer apps can differ.
- Nobody controls what an AI app says, so Namova does not promise results.
- To disconnect, remove the connector in the app you added it to, or end the connection from your Namova account settings.

## Security

- Read only: no tool changes anything in your account.
- Sign-in uses OAuth 2.1 with PKCE, and every tool call needs a valid token.
- You only see your own workspace's results.
- To report a security issue, see [SECURITY.md](SECURITY.md) and [namova.ai/security](https://namova.ai/security).

## Links

- Website: [namova.ai](https://namova.ai)
- How to connect, with screenshots: [namova.ai/connect](https://namova.ai/connect/)
- Privacy policy: [namova.ai/privacy](https://namova.ai/privacy)
- Terms: [namova.ai/terms](https://namova.ai/terms)
- Support: [support@namova.ai](mailto:support@namova.ai)

This repository is licensed under a proprietary license, see [LICENSE](LICENSE). Release notes are in [CHANGELOG.md](CHANGELOG.md).

Namova is a trading name of Scale It Up Media Ltd, registered in England and Wales, company number 15538327.
