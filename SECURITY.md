# Security policy

Review and trust the relay before using it. It receives the authorization header and request stream from Codex over loopback HTTP, then forwards the request over certificate-verified HTTPS to a fixed official host. Its scope is the configured Codex Responses route.

## Relay and installer controls

- The relay binds to `127.0.0.1`, requires a Host matching the listening port, and rejects requests with a browser Origin.
- It accepts GET and POST under `/backend-api/codex/`. It answers an authenticated WebSocket handshake locally with 426. It rejects CONNECT, unsupported methods, external URLs, and path traversal.
- The only upstream destination is `https://chatgpt.com:443`, with `rejectUnauthorized: true`. Redirects are returned to Codex.
- The relay passes through upstream HTTP statuses and leaves POST retries to Codex. This avoids re-executing a request inside the relay.
- Streaming preserves the original bytes, including compressed payloads, using backpressure. Codex determines completion from the SSE stream.
- Node limits request headers to 30 seconds and request receipt to 15 minutes. The upstream socket has a separate 15-minute inactivity timeout.
- The relay processes credentials in transit. It leaves login files untouched and omits headers, query strings, prompts, responses, and raw exceptions from its logs.
- The service runs as the user. App signatures, TLS settings, firewall rules, and system proxies remain intact.
- Runtime files and backups live in the user's data directory. Unix installations use private permissions. New Windows runtime directories restrict access to the current user and SYSTEM.
- The installer backs up settings and checks fingerprints and TOML semantics before editing. A conflict blocks the change, and settings outside the managed block remain semantically equivalent.

## Security boundaries

Local software with sufficient privileges can read process memory, monitor loopback, impersonate a service on a port, or modify user files. Host and Origin checks are limited defenses, so use the relay on a trusted computer.

Upstream connections depend on DNS, TLS, the network, and service availability. Review environments with managed proxy or certificate policies separately. Keep safety and certificate checks enabled.

A running desktop process may still use old settings after rollback. The default rollback keeps the service available until the app restarts. Atomic configuration replacement reduces partial-write risk. Forced termination, power loss, or concurrent processes may still require recovery from the journal.

## Private data and reporting

Configuration backups and journals can contain secrets. Keep them local. Codex may write separate logs with its own retention and contents. Public reports should contain only relevant OS and version information, sanitized errors, and synthetic reproductions. Exclude login files, databases, complete settings, credentials, conversations, and raw logs.

The project has no telemetry, remote configuration, automatic updates, or credential collection. The installer uses a pinned TOML parser from npm. The running relay has zero third-party dependencies. Dependency audits cover known package advisories.
