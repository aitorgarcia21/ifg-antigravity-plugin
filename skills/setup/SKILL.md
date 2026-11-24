---
name: setup
description: Connect the IFG official tax law MCP server in Antigravity (OAuth 2.1 sign-in) and verify that official sources respond properly.
---

# Setting up IFG

1. This plugin configures the remote MCP server `https://ifg.tax/v1/mcp` (Streamable HTTP, OAuth 2.1 with PKCE).
2. Authenticate once when Antigravity prompts for OAuth sign-in, or open **Additional Options (...) > MCP Servers** and authorize the `ifg` server.
3. On the IFG sign-in page, sign in or create an account (7-day free trial, no card required; when the trial ends, access stops unless you subscribe).
4. Verify the connection by calling `coverage()` or `search_authority` with `query: "CGI 145"` and `jurisdiction: "FR"`, then `get_authority` on the returned id. A response with `verification: verified` and a clickable official publisher link confirms the setup works.
5. Support: contact@ifg.tax. Security: https://ifg.tax/security. Privacy policy: https://ifg.tax/privacy-policy.
