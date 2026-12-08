# Changelog

## [0.16.3](https://github.com/saya6k/ha-app-code-interpreter/releases/tag/v0.16.3)

## What's Changed

## Bug Fixes

* fix: a second conversation is not refused as nested; find prefers focused names (#34) @saya6k

**Full Changelog**: https://github.com/saya6k/ha-app-code-interpreter/compare/v0.16.2...v0.16.3

## [0.16.2](https://github.com/saya6k/ha-app-code-interpreter/releases/tag/v0.16.2)

## What's Changed

## Bug Fixes

* fix: a tool that refuses its arguments is a tool error, not unreachable (#33) @saya6k

**Full Changelog**: https://github.com/saya6k/ha-app-code-interpreter/compare/v0.16.1...v0.16.2

## [0.16.1](https://github.com/saya6k/ha-app-code-interpreter/releases/tag/v0.16.1)

## What's Changed

## Bug Fixes

* fix: agents find and call tools more reliably (#32) @saya6k

## Maintenance

* ci: autolabel on pull_request, not pull_request_target (#31) @saya6k

**Full Changelog**: https://github.com/saya6k/ha-app-code-interpreter/compare/v0.16.0...v0.16.1

## [0.16.0](https://github.com/saya6k/ha-app-code-interpreter/releases/tag/v0.16.0)

## What's Changed

## ⚠️ Breaking changes

* feat!: a skill is a guide; every save raises a notification (#30) @saya6k

## New Features

* feat: the app reloads its own MCP entry when it starts (#29) @saya6k

**Full Changelog**: https://github.com/saya6k/ha-app-code-interpreter/compare/v0.15.0...v0.16.0

## [0.15.0](https://github.com/saya6k/ha-app-code-interpreter/releases/tag/v0.15.0)

## What's Changed

## ⚠️ Breaking changes

* feat!: skills are in force once saved; prompts follow Claude Code's (#28) @saya6k

**Full Changelog**: https://github.com/saya6k/ha-app-code-interpreter/compare/v0.14.0...v0.15.0

## [0.14.0](https://github.com/saya6k/ha-app-code-interpreter/releases/tag/v0.14.0)

## What's Changed

## New Features

* feat: guides, skills made of instructions the user saves and edits (#27) @saya6k
* feat: plugins admin_tools keeps some of a server's tools for administrators (#26) @saya6k
* feat: ha.find(text), ha.admin.find(text) and plugins.find(text) (#25) @saya6k

**Full Changelog**: https://github.com/saya6k/ha-app-code-interpreter/compare/v0.13.0...v0.14.0

## [0.13.0](https://github.com/saya6k/ha-app-code-interpreter/releases/tag/v0.13.0)

## What's Changed

## New Features

* feat: name the user's skills at a conversation's start; skills.find(text) (#24) @saya6k

**Full Changelog**: https://github.com/saya6k/ha-app-code-interpreter/compare/v0.12.0...v0.13.0

## [0.12.0](https://github.com/saya6k/ha-app-code-interpreter/releases/tag/v0.12.0)

## What's Changed

## ⚠️ Breaking changes

* feat!: drop list_sessions and close_session; point skill requests at skills.request() (#23) @saya6k

**Full Changelog**: https://github.com/saya6k/ha-app-code-interpreter/compare/v0.11.1...v0.12.0

## [0.11.1](https://github.com/saya6k/ha-app-code-interpreter/releases/tag/v0.11.1)

## What's Changed

## Bug Fixes

* fix: skill requests show each tool argument's type and allowed values (#22) @saya6k

**Full Changelog**: https://github.com/saya6k/ha-app-code-interpreter/compare/v0.11.0...v0.11.1

## [0.11.0](https://github.com/saya6k/ha-app-code-interpreter/releases/tag/v0.11.0)

## What's Changed

## New Features

* feat: plugins take any LLM API; skills.request() asks for a skill in a conversation (#21) @saya6k

**Full Changelog**: https://github.com/saya6k/ha-app-code-interpreter/compare/v0.10.0...v0.11.0

## [0.10.0](https://github.com/saya6k/ha-app-code-interpreter/releases/tag/v0.10.0)

## What's Changed

## ⚠️ Breaking changes

* feat!: the MCP endpoint answers only Home Assistant (discovery token) (#20) @saya6k

**Full Changelog**: https://github.com/saya6k/ha-app-code-interpreter/compare/v0.9.0...v0.10.0

## [0.9.0](https://github.com/saya6k/ha-app-code-interpreter/releases/tag/v0.9.0)

## What's Changed

## New Features

* feat: plugins — MCP servers Home Assistant reaches, per-server access (#19) @saya6k
* feat: ask for a skill with hassio.app_stdin; skills carry a uses manifest (#18) @saya6k

**Full Changelog**: https://github.com/saya6k/ha-app-code-interpreter/compare/v0.8.0...v0.9.0

## [0.8.0](https://github.com/saya6k/ha-app-code-interpreter/releases/tag/v0.8.0)

## What's Changed

## New Features

* feat: GetLiveContext results carry the entities parsed (#17) @saya6k

**Full Changelog**: https://github.com/saya6k/ha-app-code-interpreter/compare/v0.7.0...v0.8.0

## [0.7.0](https://github.com/saya6k/ha-app-code-interpreter/releases/tag/v0.7.0)

## What's Changed

## New Features

* feat: skills proposed from finished sessions by an AI Task, approved by an admin (#16) @saya6k

## Bug Fixes

* fix: one logo for light and dark themes; drop dark_logo.png (#15) @saya6k

**Full Changelog**: https://github.com/saya6k/ha-app-code-interpreter/compare/v0.6.0...v0.7.0

## [0.6.0](https://github.com/saya6k/ha-app-code-interpreter/releases/tag/v0.6.0)

## What's Changed

## New Features

* feat: continue the latest session; one HA connection per run (#14) @saya6k

**Full Changelog**: https://github.com/saya6k/ha-app-code-interpreter/compare/v0.5.0...v0.6.0

## [0.5.0](https://github.com/saya6k/ha-app-code-interpreter/releases/tag/v0.5.0)

## What's Changed

## ⚠️ Breaking changes

* feat!: one run_code tool for scripts; docs and identity for Code Mode (#12) @saya6k
* feat!: run_code runs JavaScript in a Node REPL (#8) @saya6k

## New Features

* feat: ha.admin.hab() for administrators, with Claude Code's dontAsk rules (#13) @saya6k
* feat: ha.* in REPL cells through Home Assistant's MCP Server (#11) @saya6k
* feat: share.list, share.import and share.export from REPL cells (#10) @saya6k
* feat: $, file, write, sleep and log globals in the REPL (#9) @saya6k

## Maintenance

* chore: run local docker through socktainer, not linux-test (#7) @saya6k
* chore: drop the experimental stage from the app config (#5) @saya6k

**Full Changelog**: https://github.com/saya6k/ha-app-code-interpreter/compare/v0.4.0...v0.5.0

## [0.4.0](https://github.com/saya6k/ha-app-code-interpreter/releases/tag/v0.4.0)

## What's Changed

## New Features

* feat: add pypdf and pdfplumber; drop package test suites from the sandbox (#4) @saya6k

**Full Changelog**: https://github.com/saya6k/ha-app-code-interpreter/compare/v0.3.0...v0.4.0

## [0.3.0](https://github.com/saya6k/ha-app-code-interpreter/releases/tag/v0.3.0)

## What's Changed

## New Features

* `network_allowlist: ["*"]` allows any public host on port 443 (`"*:port"` for others). IP literals and non-public addresses stay refused, so Home Assistant and the LAN remain unreachable. (#3)

## Bug Fixes

* fix: harden sandbox restarts, REPL errors and audit accuracy; allow "*" egress (#3) @saya6k
  * A REPL restart survives a cancelled call, and the session and its files are kept.
  * `run_command` reports fork/thread limits instead of killing the REPL.
  * `/share` import/export and audit hashing no longer block other sessions.
  * Audit log: violations are classified accurately, and failed upstream connects are no longer shown as allowed.
  * The startup self-check fails closed instead of stopping the app.

**Full Changelog**: https://github.com/saya6k/ha-app-code-interpreter/compare/v0.2.0...v0.3.0

## [0.2.0](https://github.com/saya6k/ha-app-code-interpreter/releases/tag/v0.2.0)

## What's Changed

## New Features

* feat: Ingress panel for live sessions and the audit log (#2) @saya6k

**Full Changelog**: https://github.com/saya6k/ha-app-code-interpreter/compare/v0.1.0...v0.2.0

## [0.1.0](https://github.com/saya6k/ha-app-code-interpreter/releases/tag/v0.1.0)

## What's Changed

First stable release of **Code Interpreter**: stateful Python for Assist conversation agents over MCP. Each session runs in a bubblewrap sandbox inside the app, and the app runs with protection mode on.

## New Features

* feat: Code Interpreter app with bubblewrap sandboxes (#1) @saya6k

See [DOCS](https://github.com/saya6k/ha-app-code-interpreter/blob/main/code-interpreter/DOCS.md) for tools, limits, network access and the security model.

**Full Changelog**: https://github.com/saya6k/ha-app-code-interpreter/commits/v0.1.0

