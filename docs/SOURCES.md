# Engineering references

The initial investigation took place on 2026-10-31. These sources explain the design and its dependencies. Issue status and upstream source can change. Setup uses a live check with the locally installed version.

| Source | Relevance |
| --- | --- |
| [Codex configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference) | Built-in `openai_base_url` and user-level provider settings |
| [Codex client source](https://github.com/openai/codex/blob/main/codex-rs/core/src/client.rs) | HTTP fallback after a 426 response |
| [Codex model-provider source](https://github.com/openai/codex/blob/main/codex-rs/model-provider-info/src/lib.rs) | Built-in provider capabilities and endpoint override behavior |
| [openai/codex #29156](https://github.com/openai/codex/issues/29156) | Provider routing in existing desktop conversations |
| [openai/codex #24648](https://github.com/openai/codex/issues/24648) | Default provider filters in `thread/list`, including `null` and `[]` |
| [openai/codex #27381](https://github.com/openai/codex/issues/27381) | Request for an official HTTPS-only option |
| [openai/codex #19821](https://github.com/openai/codex/issues/19821) | Retry and fallback behavior across failure stages |
| [openai/codex #34583](https://github.com/openai/codex/issues/34583) | Compatibility concerns when replacing a CLI bundled with macOS |
| [Vekil WebSocket documentation](https://github.com/sozercan/vekil/blob/main/docs/responses-websocket.md) | A separate implementation illustrating 426 fallback |
| [Node.js HTTP](https://nodejs.org/api/http.html) and [HTTPS](https://nodejs.org/api/https.html) | Streaming, header handling, and the TLS client |
| [Node.js request timeouts](https://nodejs.org/docs/latest-v24.x/api/http.html#serverrequesttimeout) | Request upload deadlines and the native HTTP 408 response |
| [Microsoft ScheduledTasks](https://learn.microsoft.com/en-us/powershell/module/scheduledtasks/register-scheduledtask) | Windows user-level service registration |
| [PowerShell #27774](https://github.com/PowerShell/PowerShell/issues/27774) | Inherited module paths can load modules for the wrong PowerShell edition. The installer isolates the system module path for its own child process |

The management CLI uses [`smol-toml` 1.9.1](https://github.com/squirrelchat/smol-toml) (BSD-3-Clause). `package-lock.json` pins the exact version and registry integrity. The service uses only Node.js built-ins. `npm ci --ignore-scripts` skips dependency installation scripts.

GitHub Actions uses commit-pinned releases of `actions/checkout` and `actions/setup-node`. CI uses offline fixtures and does not exercise live accounts or the desktop UI.
