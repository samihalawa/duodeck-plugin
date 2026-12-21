# DuoDeck Marketplace Submission Pack

- **Plugin slug:** `duodeck`
- **Version:** `1.5.1`
- **Publisher:** Agents AI Ltd. (`support@megawebs.com`)
- **MCP Endpoint:** `https://duodeck.megawebs.com/mcp` (Streamable HTTP, per-Mac Bearer token or `/mcp/<token>`)
- **Discovery Metadata:** `https://duodeck.megawebs.com/.well-known/mcp.json`
- **Website:** `https://duodeck.megawebs.com`
- **Support:** `https://duodeck.megawebs.com/support`
- **Privacy:** `https://duodeck.megawebs.com/privacy`
- **Terms:** `https://duodeck.megawebs.com/terms`
- **Repository (Public):** `https://github.com/samihalawa/2026-CODEX-DuoDeck`
- **Mirror (for root-level directory sync):** `https://github.com/samihalawa/duodeck-plugin`
- **Tools (14):** `screenshot`, `screen_info`, `ask`, `locate`, `wait` (read-only), `move` (non-destructive), `scroll`, `click`, `double_click`, `right_click`, `drag`, `type_text`, `press_keys`, `act` — all carrying explicit MCP `title` and `annotations` (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`).
- **Skills (2):** `get-started`, `mac-control`.
- **Review Cases:** `docs/review-cases.json` (5 positive, 3 negative).
- **Note for reviewers:** Connecting to a live Mac requires DuoDeck Host (macOS 14+) with Screen Recording & Accessibility permissions and **Remote Control (MCP)** enabled. Without an active host session, `POST /mcp/<token>` returns structured JSON-RPC `-32001` (`Your Mac is offline or DuoDeck Host is not running`), and missing/invalid tokens return HTTP `401` with a `WWW-Authenticate` challenge and actionable setup guidance.
