# OptimalCentral MCP server

OptimalCentral is the operating system for your Amazon business. Its remote MCP server lets Claude, ChatGPT, Gemini or any MCP client answer questions from your own OptimalCentral data: sales and traffic, ad alerts, FBA inventory, listing audits, keyword ranks and reimbursement claims.

- **Server URL:** `https://www.optimalcentral.com/mcp` (Streamable HTTP)
- **Sign-in:** OAuth 2.1 with PKCE and dynamic client registration. Each user signs in with their own OptimalCentral account and sees only their own data.
- **Tools:** 15. 13 only read data. 2 start new work inside OptimalCentral: a listing audit and a tracked keyword. Nothing changes your Amazon account.
- **Plans:** Brand and Enterprise, or the 14-day free trial (read-only).

## Add it

- **Claude:** find OptimalCentral in the connector directory, or add a custom connector with the URL above.
- **Gemini:** Settings → Connected Apps → Add a custom app, then paste the URL.
- **Any MCP client:** add a remote server with the URL above and sign in when asked.

Setup guide: [optimalcentral.com/help/mcp](https://www.optimalcentral.com/help/mcp) · Privacy: [optimalcentral.com/privacy.html](https://www.optimalcentral.com/privacy.html) · Support: support@optimalcentral.com

This repository holds the listing for the official MCP Registry (`server.json`). The server itself is hosted by OptimalCentral.
