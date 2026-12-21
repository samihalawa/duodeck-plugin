---
name: mac-control
description: Operate a connected macOS desktop reliably and safely using DuoDeck's 14 visual MCP tools (screen_info, screenshot, locate, ask, click, double_click, right_click, move, drag, scroll, type_text, press_keys, wait, act). Use when inspecting or controlling the user's Mac screen, System Settings, native apps, dialogs, or lock screen.
---

# Safe Visual Mac Control (DuoDeck)

Follow a disciplined **observe → act → verify** loop so every click, drag, and keystroke lands on the right element.

## Core Rules

1. **Always inspect before acting:** Start with `screen_info` (displays, `frontmost_app`, `lock_state`, `accessibility_trusted`) and `screenshot`. Never guess coordinates from memory.
2. **Use coordinates from the latest screenshot:** Pixel coordinates passed to `click`, `double_click`, `right_click`, `move`, `drag`, and `scroll` map directly to the returned JPEG screenshot dimensions.
3. **Prefer read-only tools first:** Use `screen_info`, `screenshot`, `ask`, and `locate` to understand what is visible before calling mutating tools (`click`, `type_text`, `press_keys`, `drag`, `act`).
4. **Verify after every state-changing step:** After clicking a button, pressing a shortcut, or typing into a dialog, call `wait` (0.3–1.5 s when animating) and capture a fresh `screenshot` to confirm the expected outcome.
5. **Handle multi-display setups explicitly:** If `screen_info` lists more than one display, pass `display_id` to `screenshot` so you work on the right screen.
6. **Respect safety & stop controls:** Pressing **Esc twice** physically on the Mac cancels an active built-in visual-agent (`act` / Assistant) run. To immediately halt discrete external MCP calls (`click`, `type_text`, `press_keys`, etc.), toggle off **Remote Control (MCP)** or click **Revoke & Disable** in **DuoDeck Host › Assistant**. Confirm with the user before destructive actions (deleting files, submitting forms, payments, sending emails/messages, or modifying privacy/security settings).

## Choosing the Right Tool

| Goal | Best Tool |
|---|---|
| Check connection, displays, lock state, permissions | `screen_info` |
| See the live desktop, dialogs, System Settings, password prompts | `screenshot` |
| Answer a factual question about the current screen | `ask` |
| Find exact `(x, y)` center of a button, field, or icon | `locate` |
| Single targeted UI interaction | `click`, `double_click`, `right_click`, `move`, `drag`, `scroll` |
| Enter Unicode text (never use to bypass Keychain/Touch ID/sudo prompts without explicit user consent) | `type_text` |
| Trigger macOS shortcuts (`cmd+space`, `cmd+tab`, `enter`, `esc`) | `press_keys` |
| Short UI transition pause (max 30 s) | `wait` |
| Self-contained multi-step GUI goal via DuoDeck Host's built-in visual model | `act` |

## Common Workflows

### Open an app or System Settings pane
1. Call `press_keys` with `cmd+space` (Spotlight).
2. `wait` `0.4` s → `screenshot` to confirm Spotlight is focused.
3. `type_text` with the app name (e.g., `System Settings`) → `press_keys` `enter`.
4. `wait` `0.8` s → `screenshot` to verify the window opened.

### Interact with dialogs or menus
- Use `locate` with a concise visual description (e.g., `"Allow button inside the confirmation sheet"`), confirm `found: true`, then `click` at the returned `(x, y)`.
- Capture a fresh `screenshot` immediately afterward to verify the dialog closed or changed state.

### Locked Mac
- Inspect `screen_info`: confirm `lock_state` is `"locked"` and `allow_at_lock_screen: true`.
- Capture `screenshot` to verify the password field is visible on the active physical display.
- Only enter credentials explicitly provided by the user in the active request.
- Wait 1.5 s and re-check `screen_info` to confirm `lock_state: "unlocked"`.

### Error Recovery
- If a click misses or nothing changes, take a fresh `screenshot` before retrying — a sheet, popover, or focus change may have moved the target.
- Never attempt to bypass macOS Keychain (e.g., `"com.agentsai.duodeck.agent"`), Touch ID, or sudo prompts silently. Describe the visible dialog and let the user approve or deny directly on the Mac.
- If `DuoDeck` returns `-32001` or `401`, stop retrying and run the `get-started` troubleshooting table.
