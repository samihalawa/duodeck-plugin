---
name: get-started
description: Guide users through installing DuoDeck Host on macOS, enabling Remote Control (MCP), connecting their private Mac relay URL or Bearer token, verifying connectivity with screen_info and screenshot, and fixing common setup issues. Use when a user first installs DuoDeck, asks how to connect their Mac, or gets offline/authentication errors from DuoDeck MCP tools.
---

# Get Started with DuoDeck

Use this skill whenever someone installs DuoDeck, sets up remote Mac control for the first time, switches clients, or hits a connection error (`-32001`, `401`, `-32003`, or `accessibility_trusted: false`).

## Prerequisites

- **Mac:** macOS 14 (Sonoma) or later running **DuoDeck Host** (signed & notarized). Download: `https://duodeck.megawebs.com/#download`
- **Optional iPhone / iPad companion:** DuoDeck on the App Store (`https://apps.apple.com/app/id6816359860`) for touch, trackpad, shortcut decks, lock-screen unlock, and floating Assistant control.

## 3-Step Setup

1. **Install & grant macOS permissions**
   - Open **DuoDeck Host** from Applications.
   - In **System Settings › Privacy & Security**, grant **Screen Recording** (to capture screenshots) and **Accessibility** (to click, drag, scroll, and type).
2. **Turn on Remote Control (MCP)**
   - In **DuoDeck Host › Assistant**, toggle **Remote Control (MCP)** on.
   - Your Mac maintains an outbound WebSocket to `wss://duodeck.megawebs.com/relay/host` — no port forwarding or VPN is required.
   - Click **Copy URL** to get your private endpoint: `https://duodeck.megawebs.com/mcp/<token>`. The token is the final path segment and can also be sent as `Authorization: Bearer <token>` to `https://duodeck.megawebs.com/mcp`.
3. **Connect your AI client**
   - **Plugin token prompt (recommended):** When installing the plugin in Claude, enter the token segment after `/mcp/` in the **DuoDeck MCP Token** field (`sensitive: true`). No environment variable export is needed.
   - **Claude Code direct URL:**
     ```sh
     claude mcp add --transport http duodeck https://duodeck.megawebs.com/mcp/<token>
     ```
   - **Hosted web connectors (Claude.ai / ChatGPT):** Use the **DuoDeck MCP Token** field (`userConfig`, `sensitive: true`) when prompted on install, or add your private connector URL directly where supported. Shell environment variables are only for local CLI configurations.
   - **Codex (`~/.codex/config.toml`):**
     ```toml
     [mcp_servers.duodeck]
     url = "https://duodeck.megawebs.com/mcp/<token>"
     ```
   - **Cursor (`mcp.json`):**
     ```json
     { "mcpServers": { "duodeck": { "url": "https://duodeck.megawebs.com/mcp/<token>" } } }
     ```
   - **Never commit, paste into public issues, or log your token.** Rotate it in DuoDeck Host anytime.

## First Verification Check

Always run these two read-only calls first before attempting any click or key chord:

1. Call `screen_info` to confirm:
   - `accessibility_trusted: true`
   - `displays`: physical display IDs, widths, heights, and main display flag
   - `frontmost_app` and `lock_state` (`unlocked` vs `locked`)
2. Call `screenshot` (no arguments for the main display, or pass `display_id` from `screen_info`) and confirm you receive a JPEG image with matching pixel dimensions.

If both succeed, tell the user their Mac is connected, name the display resolution, frontmost app, and lock state, and remind them of the stop controls: press **Esc twice** on the Mac to cancel an active built-in visual-agent (`act` / Assistant) run, or toggle off **Remote Control (MCP)** (or click **Revoke & Disable**) in **DuoDeck Host › Assistant** to halt all external MCP calls immediately.

## Safety Rules

- Ask before performing irreversible actions (deleting files, sending external messages, purchases, or changing system security settings).
- Never attempt to bypass macOS Keychain, Touch ID, or password prompts silently. Describe the visible dialog and let the user decide.
- If the user asks to unlock their Mac, verify `allow_at_lock_screen: true` in `screen_info` and only proceed with credentials the user explicitly supplies in the session.

## Troubleshooting

| Symptom / Error | Likely Cause | Fix |
|---|---|---|
| JSON-RPC `-32001` (`Your Mac is offline or DuoDeck Host is not running`) | Mac is asleep, DuoDeck Host is quit, or **Remote Control (MCP)** is off | Open DuoDeck Host › Assistant, verify toggle is ON and status reads `Connected to relay`. |
| HTTP `401` (`Missing or invalid MCP token`) | `DUODECK_MCP_TOKEN` missing, truncated, or rotated | Copy a fresh URL/token from DuoDeck Host › Assistant › **Copy URL**. |
| JSON-RPC `-32003` (timeout) | Mac lost network or `act` exceeded 180 s | Re-check `screen_info`, simplify the goal, or use direct `screenshot` + step tools. |
| `accessibility_trusted: false` | macOS Accessibility permission not granted | Enable DuoDeck Host in **System Settings › Privacy & Security › Accessibility**, then relaunch DuoDeck Host. |
| Blank/black screenshot | Screen Recording permission missing or revoked | Enable DuoDeck Host in **System Settings › Privacy & Security › Screen Recording**, then relaunch DuoDeck Host. |
| macOS Keychain dialog over window | Host reading saved agent config (`com.agentsai.duodeck.agent`) | Tell the user to click **Always Allow** or **Deny** directly on the Mac. |
| HTTP `429` | More than 20 requests/second | Pace requests; wait 1 second before retrying. |
