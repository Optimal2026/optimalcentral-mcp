# OptimalCentral MCP server

[![OptimalCentral MCP connector](https://glama.ai/mcp/connectors/io.github.Optimal2026/optimalcentral/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.Optimal2026/optimalcentral)

OptimalCentral is the operating system for your Amazon business. Its remote MCP server lets Claude, ChatGPT, Gemini or any MCP client answer questions from the listing audits, keyword rank history and search visibility scans OptimalCentral produced for your account.

- **Server URL:** `https://www.optimalcentral.com/mcp` (Streamable HTTP)
- **Sign-in:** OAuth 2.1 with PKCE and dynamic client registration. Each user signs in with their own OptimalCentral account and sees only their own data.
- **Tools:** 6, all read-only: `list_audits`, `get_audit`, `list_rank_keywords`, `get_rank_history`, `list_visibility_trackers`, `get_visibility`. The server cannot start work, change anything, or reach your Amazon seller or advertising account. Run audits and add keywords on optimalcentral.com; the client reads the results.
- **Plans:** Brand and Enterprise, or the 14-day free trial (read-only).

## Add it

- **Claude:** find OptimalCentral in the connector directory, or add a custom connector with the URL above.
- **Gemini:** Settings → Connected Apps → Add a custom app, then paste the URL.
- **Any MCP client:** add a remote server with the URL above and sign in when asked.

Setup guide: [optimalcentral.com/help/mcp](https://www.optimalcentral.com/help/mcp) · Privacy: [optimalcentral.com/privacy.html](https://www.optimalcentral.com/privacy.html) · Support: support@optimalcentral.com

This repository holds the listing for the official MCP Registry (`server.json`). The server itself is hosted by OptimalCentral.
