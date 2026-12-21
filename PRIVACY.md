# DuoDeck Plugin Privacy Policy

Updated: 21 December 2026

Full policy: https://duodeck.megawebs.com/privacy

- **Off by default:** Remote Control (MCP) stays disabled until you enable it inside DuoDeck Host › Assistant.
- **Transient relay routing:** Your Mac opens an outbound WebSocket to `https://duodeck.megawebs.com/relay/host`. The relay keeps only the SHA-256 hash of your per-Mac token in memory, never logs tokens, and forwards JSON-RPC requests and screenshots in transit without persisting them.
- **Local-first control:** Standard iPhone/iPad ↔ Mac control connects directly over your local network with no relay, no ad SDK, and no third-party tracking SDK.
- **Permissions:** macOS requires Screen Recording (for screenshots) and Accessibility (for input events). You can revoke either permission or rotate/disable your MCP token at any time.
- **Contact:** support@megawebs.com · Agents AI Ltd.
