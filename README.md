# Codex HTTP Relay

A local HTTP/SSE fallback for a specific WebSocket reconnection problem in the official Codex client. It preserves the built-in `openai` provider and includes compatibility checks, a live smoke test, a user-level service, configuration backup, and rollback.

The relay is an independent workaround for Codex installations signed in with a ChatGPT account. HTTP remains subject to network interruptions, authentication failures, rate limits, and timeouts. The installer stops when it detects API-key authentication, a custom provider, or conflicting routing.

## Install with an AI assistant

Copy the following request into an assistant with access to your terminal and local files.

> Clone https://github.com/alpiex1336-code/codex-http-relay into a separate directory and read AGENTS.md and INSTALL_FOR_AGENTS.md. Check whether the workaround applies to my Codex WebSocket reconnection problem. If it applies, run the tests and install it with the live smoke checks. Roll back if the checks fail. Keep the official app, built-in provider, and chat history intact. Ask me to act when you need me to restart the app, sign in, identify the active installation, or resolve a conflict you cannot determine. Report the CLI and desktop results separately.

The assistant can run the checks, install the service, and roll back common failures. Save your work before restarting the desktop app. A restart is required for the app to read its new configuration.

## How it works

```text
Official Codex client (built-in openai provider)
    │ Attempts a Responses WebSocket connection
    ▼
Local relay at 127.0.0.1 returns HTTP 426
    │ Codex falls back to HTTP
    ▼
HTTP/SSE → local relay → certificate-verified HTTPS → chatgpt.com
```

The built-in provider accepts an endpoint override through [`openai_base_url`](https://learn.chatgpt.com/docs/config-file/config-reference). The [official client source](https://github.com/openai/codex/blob/main/codex-rs/core/src/client.rs) implements the 426 fallback. The live checks verify that it works with the CLI actually bundled with your desktop app.

Keeping the built-in provider ID preserves the provider routing used by existing chats and history filters. See the Codex reports on [existing chat routing](https://github.com/openai/codex/issues/29156) and [history filtering](https://github.com/openai/codex/issues/24648) for the behavior this is designed to avoid.

## Compatibility

| Environment | Support and evidence |
| --- | --- |
| macOS with Node.js 24.14.0 | Offline tests, a LaunchAgent smoke test, and a live CLI smoke test |
| Original macOS case | Existing chat over HTTP, archive UI, and native image generation were checked separately after a desktop restart with bundled CLI `0.166.0-alpha.5.1` |
| Full installer | Setup and rollback tested with isolated configuration fixtures |
| Native Windows | Experimental user-level Scheduled Task setup. Live Windows desktop behavior remains unverified |
| Linux | Offline tests only. Automated service installation is unavailable |
| GitHub Actions | Offline checks on macOS, Windows, and Linux |

See the [compatibility notes](docs/COMPATIBILITY.md) and [validation record](docs/VALIDATION.md). Rerun verification after updating the app or Node.js.

## Install manually

Install [Node.js LTS](https://nodejs.org/en/download) version 24 or later and Git. Sign in with your ChatGPT account in the official desktop app.

```sh
git clone https://github.com/alpiex1336-code/codex-http-relay.git
cd codex-http-relay
npm ci --ignore-scripts
npm test
node bin/codex-http-relay.mjs doctor
node bin/codex-http-relay.mjs setup --live
```

The same commands work in PowerShell. Proceed with setup only if `doctor` returns `applicable: true`. Setup runs two short requests under your existing ChatGPT account, using a small amount of your regular usage allowance. Both must succeed.

If multiple CLI installations are present, pass the executable bundled with the desktop app using `--codex-bin "FULL_PATH"`. Use `--model MODEL_ID` if you need to select a model available to your account. If you use a custom Codex configuration directory, pass the same `--codex-home "FULL_PATH"` to every management command.

A successful install reports `backend_verified_desktop_pending`. Save your work, quit and reopen the desktop app, then run these checks.

```sh
node bin/codex-http-relay.mjs status
node bin/codex-http-relay.mjs verify --live
```

Complete a short reply in the affected chat and open the archive page to check its contents. If you use native image generation, generate a small test image inside the app. `capabilities.imageGeneration: true` confirms the capability flag. A generated image verifies the feature itself.

An optional command checks bounded local logs for route activity. Substitute your thread ID and a UTC time after restarting. It reports counts and supports only known log formats.

```sh
node bin/codex-http-relay.mjs desktop-evidence --thread-id CHAT_UUID --since 2026-10-31T10:00:00Z
```

## Roll back and uninstall

If you encounter a compatibility problem, restore the routing settings while keeping the relay available to app processes that still have the old settings loaded.

```sh
node bin/codex-http-relay.mjs rollback
```

Restart the desktop app, confirm the original routing is active, and then remove the service.

```sh
node bin/codex-http-relay.mjs uninstall
```

`uninstall` also attempts to restore the settings. Close apps still using the relay before running it directly. The tool retains private backups in a local directory with a `.removed-UUID` suffix. Run `setup --live` again if you later choose to reinstall.

Rollback preserves unrelated edits. If the managed configuration changed, the backup conflicts, or the service cannot be safely removed, the tool preserves its data and reports `recovery_required`. See [troubleshooting](docs/TROUBLESHOOTING.md) for interrupted installs, conflicting settings, and slow uploads.

## Security and maintenance

The relay listens on `127.0.0.1` and uses certificate-verified HTTPS to reach `chatgpt.com`. It handles authorization headers and conversation streams in memory, so review it before trusting it. It forwards upstream redirects and status codes to Codex and leaves POST retries to the client.

The official app, login files, and chat databases remain untouched. Keep configuration backups and raw logs private. See the [security policy](SECURITY.md) for the full scope.

The relay has no automatic updates or background telemetry. The service uses the Node.js path selected during installation. Roll back and reinstall before removing that Node.js version. Prefer a verified official HTTP-only option if one becomes available for your version.

MIT License. See the [engineering references](docs/SOURCES.md) for dependencies and upstream behavior.
