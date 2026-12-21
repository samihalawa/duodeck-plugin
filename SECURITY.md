# Security Policy

- **Off by default:** Remote Control (MCP) is disabled until explicitly enabled inside **DuoDeck Host › Assistant**.
- **Per-Mac token authentication:** Every MCP request requires a private per-Mac token (at least 16 characters) passed as `Authorization: Bearer <token>` or in the path `/mcp/<token>`. The relay stores only the SHA-256 hash in memory and never logs tokens.
- **Stop controls:**
  - Press **Esc twice** on the Mac to cancel an active built-in visual-agent (`act` / Assistant) run.
  - Toggle off **Remote Control (MCP)** or click **Revoke & Disable** in **DuoDeck Host › Assistant** to immediately drop the relay connection and halt all external MCP tool calls.
- **Sensitive prompts:** Never automate bypassing macOS Keychain, Touch ID, or system security prompts. Report the visible dialog so the Mac owner can act directly.
- **Reporting vulnerabilities:** Email `support@megawebs.com` with subject `DuoDeck Security`. Do not include your live MCP token.
