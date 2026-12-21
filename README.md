# DuoDeck Plugin & MCP Connector

Control your Mac safely from **ChatGPT**, **Claude**, **Codex**, **Cursor**, and **Antigravity** using DuoDeck Host's remote Streamable HTTP MCP server.

## What's included

- **Remote MCP connector** (`https://duodeck.megawebs.com/mcp`) exposing **14 annotated visual Mac control tools** (`screen_info`, `screenshot`, `ask`, `locate`, `click`, `double_click`, `right_click`, `move`, `drag`, `scroll`, `type_text`, `press_keys`, `wait`, `act`).
- **`get-started` skill** — Step-by-step onboarding for installing DuoDeck Host, granting Screen Recording & Accessibility, enabling Remote Control (MCP), verifying connectivity, and troubleshooting.
- **`mac-control` skill** — Best-practice observe → act → verify workflow for reliable GUI control, multi-display support, dialogs, and lock-screen handling.

## Quick start

1. Install **DuoDeck Host** (macOS 14+) from [duodeck.megawebs.com](https://duodeck.megawebs.com/#download).
2. Grant **Screen Recording** and **Accessibility** in **System Settings › Privacy & Security**.
3. Open **DuoDeck Host › Assistant**, toggle **Remote Control (MCP)** on, and click **Copy URL**.
4. Connect your assistant:
   - **Claude Directory / Plugin:** Install **DuoDeck** and paste the token segment after `/mcp/` into **DuoDeck MCP Token** (`userConfig`, `sensitive: true`).
   - **Claude Code direct URL:**
     ```sh
     claude mcp add --transport http duodeck https://duodeck.megawebs.com/mcp/<token>
     ```
   - **Codex (`~/.codex/config.toml`):**
     ```toml
     [mcp_servers.duodeck]
     url = "https://duodeck.megawebs.com/mcp/<token>"
     ```
   - **Cursor (`mcp.json`):**
     ```json
     { "mcpServers": { "duodeck": { "url": "https://duodeck.megawebs.com/mcp/<token>" } } }
     ```
5. Ask your assistant: *"Check my Mac's screen info and take a screenshot with DuoDeck."*

## Stop controls

- Press **Esc twice** on your Mac to cancel an active built-in visual-agent (`act` / Assistant) run.
- Toggle off **Remote Control (MCP)** or click **Revoke & Disable** in **DuoDeck Host › Assistant** to halt all external MCP tool calls immediately.

## Links

- Website: https://duodeck.megawebs.com
- Support: https://duodeck.megawebs.com/support
- Privacy Policy: https://duodeck.megawebs.com/privacy
- Terms of Use: https://duodeck.megawebs.com/terms
- Security: [SECURITY.md](SECURITY.md)
- Source: https://github.com/samihalawa/2026-CODEX-DuoDeck
- Publisher: Agents AI Ltd. (`support@megawebs.com`)

## License

Apache-2.0
