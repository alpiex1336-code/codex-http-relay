# Validation record

## Initial rollout (2026-10-31)

| Check | Result and scope |
| --- | --- |
| `npm test` on macOS with Node.js 24.14.0 | Passed local checks for configuration semantics, rollback conflicts, transport restrictions, compressed byte preservation, credential-free reporting, failed setup recovery, and evidence classification |
| Live preflight against the repository relay | Bundled CLI `0.166.0-alpha.5.1` and an existing ChatGPT sign-in produced a local 426, a successful HTTP request, the expected reply, and `turn.completed`. The global configuration hash stayed the same |
| `scripts/service-smoke.mjs` on macOS | Started, checked, and removed a uniquely named test LaunchAgent from temporary paths containing spaces, apostrophes, and ampersands. The test used no account and made no Codex configuration changes |
| Original private relay in the desktop app | Confirmed HTTP in an existing chat after restart. The user verified the archive page, and native image generation completed |
| Full setup using a live account and global configuration | Setup and rollback were exercised with isolated fixtures. The working legacy installation was preserved |
| Windows service and Windows desktop | Live behavior was unverified |
| Long-term stability and full feature coverage | Unverified |

The macOS service test surfaced two defects during the original rollout. The entry point needed to resolve symlinked paths, and teardown needed a bounded wait for service removal. Startup and teardown passed after those fixes.

## Slow uploads (2026-12-12)

Two affected turns recorded an empty HTTP 400 roughly five minutes after sending request bodies of about 40 MB after compression. The previous relay had a five-minute request receipt deadline and converted client errors to 400. Offline regression tests exercise slow request receipt through the HTTP parser, confirm completed SSE for requests above the former deadline, and verify that an expired upload returns 408 and releases its active request slot.

A real-time loopback test sent the same 40,542,558-byte synthetic upload through the previous legacy and repository builds and through the updated repository build. Both previous builds returned an empty 400 at 300 seconds. The updated build forwarded the complete body byte-for-byte and returned HTTP 200 with `response.completed` at 317 seconds. The test used a local mock upstream.

Both the locally patched legacy relay and the updated repository executable completed a live tool round trip with bundled CLI `0.177.1` on macOS. Those live checks used short requests. The original large desktop turn and live Windows desktop behavior remain unverified.

Private chats, account files, raw diagnostics, and generated images remain local. Each installation requires its own preflight and post-install smoke test.
