# Troubleshooting

| Symptom | What to check |
| --- | --- |
| `doctor` cannot identify a unique executable | Open the desktop app, locate the CLI it bundles, and pass that path with `--codex-bin` |
| `applicable: false` due to existing routing | Preserve the route while checking which relay, provider, or profile owns it. Setup leaves another installation in place |
| `accountType` differs from `chatgpt` | Sign in with a compatible ChatGPT account in the official app. Keep credentials private |
| Preflight fails | Routing has yet to change. Check the bundled version, sign-in, rate limits, network, and upstream service |
| `backend_verified_desktop_pending` | Restart the desktop app and check an existing conversation |
| CLI succeeds but an existing desktop chat still reconnects | Check which app restarted, its `CODEX_HOME`, the chat provider, and any routing override |
| Archive page is empty | Check the app restart and original provider ID before making any changes. Leave chat history intact |
| Health check fails | Verify the Node.js path, the user-level service, and the listening port. Identify any process using the port before stopping it |
| `rolled_back_after_failure` | The original route is retained or restored, the new service is removed, and backups remain. Inspect the failure before retrying |
| `recovery_required` | Preserve the runtime, journal, and service. Compare the current configuration with the backup before changing anything |
| Managed block was edited | `rollback` refuses to overwrite it. Review the two routing settings and preserve unrelated edits |
| A `.lock` remains | Check the recorded PID and time. Remove only the affected operation's lock after confirming its process has exited |
| HTTP 401 or 429 | Check official account sign-in for 401. Check usage limits or service throttling for 429 |
| Node.js or Codex update causes trouble | Run `status` and `verify --live`. If verification fails, roll back, restart the app, and review version differences |

## Large uploads and the five-minute error

Older relay versions could return an empty HTTP 400 near the five-minute mark when Node.js timed out while receiving a request body. The relay forwards the request as it reads it, so slow writes to the upstream service can delay local request receipt. A subsequent request in a long, image-heavy Codex conversation can be large enough to encounter this limit.

Current source allows up to 15 minutes for request receipt and uses Node.js's native HTTP 408 response for an expired upload. Header receipt still has a 30-second limit. A 408 warrants checking request size and upload throughput. Upstream errors and failures after SSE starts have their own status or stream behavior.

A checkout update does not update a running service. Setup copies `relay.mjs` into its private runtime. For an installation managed by this repository, use the [rollback, restart, and uninstall sequence](../README.md#roll-back-and-uninstall), then install from the updated checkout. Use the original installation's recovery instructions for legacy relays with a different runtime layout.

## Local files

By default, `CODEX_HOME` points to the user's `.codex` directory. Pass the same `--codex-home` value to every command if using another directory.

- macOS runtime directory — `~/Library/Application Support/codex-http-relay/<home-hash>/`
- Windows runtime directory — `%LOCALAPPDATA%/codex-http-relay/<home-hash>/`
- User service — `local.codex.http-relay.<home-hash>`
- Runtime files — `install-state.json`, `config.original.toml`, and `relay.mjs`, plus `run-relay.ps1` on Windows

The first 16 characters of the configuration path's SHA-256 distinguish installations on the same machine. Keep runtime files private. `uninstall` retains the directory with a `.removed-UUID` suffix.

After a forced interruption, read the journal's `stage` and check the managed configuration block. Run `rollback` when its guards allow it. Investigate conflicts before removing the service, since the app may still route requests through it.

## Report an issue

Include the OS, Node.js and Codex versions, command, and sanitized error. Keep complete configuration, thread and account IDs, private paths, tokens, and raw logs or screenshots containing these details out of the report.
