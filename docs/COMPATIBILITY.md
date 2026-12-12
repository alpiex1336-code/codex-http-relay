# Compatibility

The workaround requires an official Codex client that supports an `openai_base_url` override, falls back to HTTP after a WebSocket handshake returns 426, and can reach the official HTTP endpoint with the current account. Proceed only when preflight verifies these conditions.

| Environment | Support |
| --- | --- |
| Native macOS with ChatGPT sign-in | Verified in the original desktop case. New installations still require a live smoke test |
| Native Windows with ChatGPT sign-in | Experimental user-level Scheduled Task installation. Native Codex desktop behavior remains unverified |
| WSL | Use a native Windows terminal for the Windows app |
| Linux | Offline tests. Automated service installation is unavailable |
| API keys, Azure, or third-party model services | The relay supports the fixed ChatGPT endpoint and ChatGPT sign-in |
| Existing relay, custom provider, or profile routing | Setup stops to preserve existing routing and chat visibility |
| Managed settings or custom HTTP proxies | Review compatibility with local policy before installing |
| Older or newer Codex versions | Use local preflight with the actual bundled CLI |

The original desktop case used macOS app `26.1027.30824` (build `22943`) and bundled CLI `0.166.0-alpha.5.1`. Existing-chat HTTP, the archive UI, and native image generation were checked separately in that environment.

Node.js 24 or later is required. Node.js 24.14.0 was used for local maintenance and verification. An unsupported SQLite API or log format can limit optional `desktop-evidence` checks. The relay itself uses standard HTTP and HTTPS APIs.

macOS uses a LaunchAgent for the signed-in user. Windows uses an interactive, limited-privilege Scheduled Task. Run setup in the user's desktop session. The service retains the Node.js path chosen during installation. An OS policy blocking Task Scheduler or PowerShell causes setup to roll back.

The original private tool used a different runtime layout. `doctor` treats that route as a conflict. See [troubleshooting](TROUBLESHOOTING.md) before migrating an existing installation.
