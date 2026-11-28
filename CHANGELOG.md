# Changelog

## v1.0.0 - 2026-11-29

First public release of the Namova remote MCP server listing.

- Server URL: `https://namova.ai/mcp` (Streamable HTTP).
- Sign-in: OAuth 2.1 with PKCE (S256), scope `namova.read`. Supports Dynamic Client Registration and Client ID Metadata Documents.
- Read only. The connector never changes anything in your account.
- Tools:
  - `list_brands`: the brands in your Namova account
  - `get_mentions`: how often AI apps mention your brand, per AI app, as a range
  - `get_competitors`: the businesses AI apps name instead of yours, and the websites they relied on
  - `get_fixes`: your fixes and their status, including the ones waiting for your approval
  - `get_analytics`: your uploaded ad and call tracking figures
  - `get_latest_report`: your latest monthly report: the month, the date it was made and where to open it
