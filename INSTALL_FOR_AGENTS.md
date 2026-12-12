# Installation and acceptance guide for agents

Use this procedure to test the HTTP/SSE workaround on a compatible official Codex installation. Describe the evidence collected at each stage.

## 1. Check authorization and environment

Confirm the user requested installation before changing settings. Identify the native macOS or Windows desktop environment. Use a native Windows terminal for a Windows desktop app. Node.js 24 or later, Git, and an official Codex installation signed in with a ChatGPT account are required. Obtain missing dependencies from official sources using the user's permitted installation method.

Clone into a separate directory, review the code and repository instructions, and run the following checks.

```sh
npm ci --ignore-scripts
npm test
node bin/codex-http-relay.mjs doctor
```

`doctor` starts the official `app-server` briefly to inspect effective settings, account type, capabilities, and archived threads. It makes no model requests and changes no routing settings. Codex may write its own logs.

If `doctor` returns `applicable: false`, stop the installation and investigate the reported reason. Typical causes include existing routing, a different authentication mode, custom providers, profile overrides, archives under another provider, and ambiguous desktop CLI installations. Preserve the chat database and existing provider assignments.

Review relevant environment-variable names such as `OPENAI_BASE_URL`, `CODEX_CLI_PATH`, `NODE_OPTIONS`, and API-key variables without exposing their values. Preserve the user's settings. Stop if an organization requires a managed setting incompatible with the relay.

## 2. Run live checks and install

```sh
node bin/codex-http-relay.mjs setup --live
```

Setup already includes preflight and uses the existing ChatGPT account for two short smoke tests. Use `--model MODEL_ID` if the account requires a specific supported model.

1. Start a temporary relay and run the bundled CLI. Verify the 426 response, the HTTP request, the expected reply, and `turn.completed`.
2. Create a private runtime directory, back up the configuration, record the installation state, and use an available port.
3. Start a user-level macOS LaunchAgent or Windows Scheduled Task and wait for health. Windows support is experimental. Respect OS policy if registration is blocked.
4. Compare the provider, visible archived threads, and capabilities. Change only the two root-level routing settings.
5. Start a fresh CLI without provider or endpoint overrides and run the second live check. Report success as `backend_verified_desktop_pending`.

Setup restores routing and removes its service on ordinary failures. If later edits conflict with rollback, it preserves the service while the app may still depend on it and reports `recovery_required`. Consult the installation journal after a forced interruption.

## 3. Restart the desktop app

Have the user save work and fully quit and reopen the Codex or ChatGPT Work app they actually use. If the app hosts the current assistant session, explain that backend checks passed and desktop verification is pending. Leave the repository path and the next command available for the follow-up.

After the restart, identify the running version and execute `status` and `verify --live`. Resolve the bundled CLI path again if the app was updated.

## 4. Verify desktop behavior

Complete a short reply in the original affected chat. Where permitted, use `desktop-evidence --thread-id UUID --since ISO_TIMESTAMP` to look for local Responses HTTP 200 activity and known failure signals after the restart. An unsupported log format means the result is unknown. Keep raw evidence private.

Open the actual archive page and confirm the expected threads are accessible. Backend counts are supplementary evidence. If the available computer-use tools cannot control the Codex window, have the user check the UI.

If the user relies on native image generation, make a small image through the app's native tool. Mark optional features that were not exercised as untested.

Keep the workaround only after the required desktop checks pass. If functionality regresses, run `rollback`, have the user restart the app, and remove the service after the restart.

## 5. Report the result

Report the platform and versions, installation status, live smoke-test results, whether the app restarted, and the available evidence for existing chats, the archive, and native image generation. Include the rollback command. Scope results to the checks performed.

Keep personal evidence local and share a sanitized summary. Obtain authorization before creating an issue, sending a message, or modifying another project.
