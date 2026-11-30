# Changelog

## [0.9.0](https://github.com/saya6k/ha-app-memory/releases/tag/v0.9.0)

## What's Changed

## ⚠️ Breaking changes

* feat!: the MCP endpoint answers only Home Assistant (discovery token) (#24) @saya6k

## New Features

* feat: identify the user from the id Home Assistant sends (#23) @saya6k

**Full Changelog**: https://github.com/saya6k/ha-app-memory/compare/v0.8.0...v0.9.0

## [0.8.0](https://github.com/saya6k/ha-app-memory/releases/tag/v0.8.0)

## What's Changed

## New Features

* feat: reload the add-on's MCP entry on every start (#22) @saya6k

## Maintenance

* chore: run local docker through socktainer, not linux-test (#21) @saya6k

**Full Changelog**: https://github.com/saya6k/ha-app-memory/compare/v0.7.1...v0.8.0

## [0.7.1](https://github.com/saya6k/ha-app-memory/releases/tag/v0.7.1)

## What's Changed

## Bug Fixes

* fix: keep the panel server up when a served file can't be read (#20) @saya6k

**Full Changelog**: https://github.com/saya6k/ha-app-memory/compare/v0.7.0...v0.7.1

## [0.7.0](https://github.com/saya6k/ha-app-memory/releases/tag/v0.7.0)

## What's Changed

## New Features

* feat: leave the embedding model out of backups (#18) @saya6k

## Maintenance

* ci: list `!` PR titles as breaking changes in release notes (#17) @saya6k

**Full Changelog**: https://github.com/saya6k/ha-app-memory/compare/v0.6.0...v0.7.0

## [0.6.0](https://github.com/saya6k/ha-app-memory/releases/tag/v0.6.0)

## What's Changed

## New Features

* feat: shorten embeddings to a smaller embedding_dimensions (Matryoshka) (#16) @saya6k

**Full Changelog**: https://github.com/saya6k/ha-app-memory/compare/v0.5.0...v0.6.0

## [0.5.0](https://github.com/saya6k/ha-app-memory/releases/tag/v0.5.0)

## What's Changed

## New Features

* feat: create /share/manuals and /data/users on start (#15) @saya6k

**Full Changelog**: https://github.com/saya6k/ha-app-memory/compare/v0.4.0...v0.5.0

## [0.4.0](https://github.com/saya6k/ha-app-memory/releases/tag/v0.4.0)

## What's Changed

## New Features

* feat: remote embedding providers, configurable chunk and context size (#14) @saya6k
* feat!: per-person memory, personal documents and one search (#13) @saya6k

## Upgrading from 0.3

- **Reload the MCP integration** in Home Assistant (Settings → Devices & services → Model Context Protocol → ⋮ → Reload). `search_manuals` and `list_manuals` are gone; one `search` now covers memories, manuals and personal documents.
- **To keep memories per person**, add this line to your conversation agent's instructions, and make sure each household member has a person linked to their login:
  ``The current user is {{ user_name }}. Pass this name as `user` to every Memory tool.``
- Existing memories become shared. The document index is rebuilt once in the background from the files.
- The panel is now called **Memory** and is open to every user; each person sees only shared things and their own.

**Full Changelog**: https://github.com/saya6k/ha-app-memory/compare/v0.3.0...v0.4.0

## [0.3.0](https://github.com/saya6k/ha-app-memory/releases/tag/v0.3.0)

## What's Changed

## New Features

* feat: searchable appliance manuals (PDF and Markdown) with an ingress panel (#12) @saya6k

**Full Changelog**: https://github.com/saya6k/ha-app-memory/compare/v0.2.0...v0.3.0

## [0.2.0](https://github.com/saya6k/ha-app-memory/releases/tag/v0.2.0)

## What's Changed

## New Features

* feat: switch the default embedding model to EmbeddingGemma 2 (#11) @saya6k
* feat: optional query/document prefixes for asymmetric embedding models (#10) @saya6k

## Maintenance

* chore: bump llama.cpp b10199 → b11496 (#9) @saya6k

## Upgrade notes

The default embedding model is now **EmbeddingGemma 2** (768 dimensions, ~296 MiB download, ~460 MiB sidecar memory — about half of before). It finds facts stored in Korean much more reliably.

- **Never changed the add-on configuration?** Nothing to do. On the first start every stored fact is re-embedded with the new model automatically.
- **Saved the configuration before?** Your saved settings still point at Qwen3, but the new `query_prefix` / `document_prefix` options take EmbeddingGemma 2's values. Either use **⋮ → Reset to defaults** in the Configuration tab to switch, or clear both prefixes to stay on Qwen3.
- The old model file `/data/models/Qwen3-Embedding-0.6B-Q8_0.gguf` (~609 MiB) is not removed automatically.

See DOCS → *Upgrading from Qwen3-Embedding* for details.

**Full Changelog**: https://github.com/saya6k/ha-app-memory/compare/v0.1.1...v0.2.0

## [0.1.1](https://github.com/saya6k/ha-app-memory/releases/tag/v0.1.1)

Fix OpenAI function schema compatibility for memory search limits.

## [0.1.0](https://github.com/saya6k/ha-app-memory/releases/tag/v0.1.0)

First stable release.

Personal fact memory for Home Assistant Assist, over MCP (streamable HTTP),
with vector semantic search. Embeddings are produced by a local llama.cpp
sidecar running Qwen3-Embedding-0.6B — no external API, no internet at query
time, no API key.

## What it does

Six tools, namespaced by Home Assistant as `memory__*`:
`save`, `get`, `search`, `similar`, `update`, `delete`.

Search matches by meaning and works across languages — a fact stored in Korean
is found by an English question about the same thing.

## Notes

- First boot downloads ~609 MiB and needs roughly 890 MiB resident once loaded.
- Changing the embedding model or its dimensions re-embeds every stored fact
  automatically. Nothing is lost, and a failure part-way leaves the database
  untouched.
- The embedding sidecar binds a unix socket rather than a TCP port, so it has
  no network address at all.

Verified in CI on both `amd64` and `aarch64`: image build plus a full container
smoke test with the real model download and real embeddings.

See [memory/DOCS.md](memory/DOCS.md) for install and options.

## Changes since v0.1.0-rc.0

* fix: put the wordmark next to the logo glyph (#5) @saya6k
* feat: add the catalog sync assets (#4) @saya6k
* chore: match the standard README, untrack SPEC.md (#3) @saya6k
* chore: untrack tasks/ (#2) @saya6k

## [0.1.0-rc.0](https://github.com/saya6k/ha-app-memory/releases/tag/v0.1.0-rc.0)

First release candidate.

Personal fact memory for Home Assistant Assist, over MCP (streamable HTTP),
with vector semantic search. Embeddings are produced by a local llama.cpp
sidecar running Qwen3-Embedding-0.6B — no external API, no internet at query
time, no API key.

## What it does

Six tools, namespaced by Home Assistant as `memory__*`:
`save`, `get`, `search`, `similar`, `update`, `delete`.

Search matches by meaning and works across languages — a fact stored in Korean
is found by an English question about the same thing (verified end to end on a
real Assist conversation, and in CI on both architectures).

## Verified in CI

Both `amd64` and `aarch64` build the image and pass the full container smoke
test, including the real model download and real embeddings.

## Notes for this RC

- First boot downloads ~609 MiB and needs roughly 890 MiB resident once loaded.
- Changing the embedding model or its dimensions re-embeds every stored fact
  automatically; nothing is lost and a failure part-way leaves the database
  untouched.
- The embedding sidecar binds a unix socket rather than a TCP port, so it has
  no network address at all.

See [memory/DOCS.md](memory/DOCS.md) for install and options.

