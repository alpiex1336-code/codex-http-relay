# Repository instructions

This repository addresses a specific WebSocket reconnection path in the official Codex client. Read [the installation guide](INSTALL_FOR_AGENTS.md), [the security policy](SECURITY.md), and [the compatibility notes](docs/COMPATIBILITY.md) before installing it.

## Language

Use Traditional Chinese for direct communication with the user and for private material intended solely for their understanding or decisions. Use English for shared project work, including source code, comments, CLI messages, documentation, repository metadata, commits, and pull requests. Preserve technical identifiers, exact error messages, URLs, and test data in their original form. Follow explicit language requests within their stated scope.

## Installation and verification

- Report offline tests, live CLI smoke tests, existing desktop chats, the archive UI, native image generation, and long-term stability as separate results. Scope claims to the environments and paths actually verified.
- When the user authorizes installation, complete the reversible steps within that scope. Use `doctor` for an initial assessment when installation has yet to be authorized.
- Keep the official app and CLI, the built-in `openai` provider, and existing authentication and history files intact. Preserve security controls, TLS verification, and network settings.
- Install only when `doctor` reports `applicable: true`. Run both live checks in `setup --live` and report their actual results.
- Use the CLI bundled with the desktop app that actually runs. Resolve ambiguous versions or installations before relying on test results. A different CLI or a new chat can provide evidence only for the path exercised.
- A successful setup reports `backend_verified_desktop_pending`. Have the user save work and restart the desktop app before checking it. Leave an app hosting the current assistant session open until the user can restart it.
- If compatibility regresses, run `rollback`, have the user restart the app, and then run `uninstall`. If the managed block changed or the tool reports `recovery_required`, preserve the service, backups, and later user edits while investigating.
- Clone into a separate directory. Keep existing projects and working relay installations intact. Explain how a different installation is managed before attempting a migration.

## Changes and diagnostics

- Reproduce a defect in a regression test when changing code. Run `npm test` and record which platforms remain unverified. Preserve the checks that surfaced the failure.
- Share only necessary versions, statuses, and counts. Keep complete configurations, `auth.json`, raw logs, SQLite files, chats, private paths, account IDs, and request payloads out of the repository and public reports.
- Follow the user's latest instructions within their scope. Explain any concrete conflict with a safety requirement before acting on the conflicting part.
