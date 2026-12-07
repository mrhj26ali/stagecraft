# Stagecraft

A plugin-oriented AI studio for generating presentations, documents,
spreadsheets, and more — built to grow by **registration, not refactoring**.

## Vision

Each deliverable type (slides, docs, spreadsheets, video scripts, …) and
each rendering engine (Slidev, Marp, Reveal, DOCX, XLSX, …) is a **plugin**.
The core runtime knows nothing about formats. Adding a capability means
dropping in a plugin and registering it — the studio grows without touching
existing code.

## Current status

**Early scaffold.** The architecture and directory layout are in place.
The Slidev-based presentation pipeline is the first working seed; the
orchestrator, agent SDK, and plugin registry are being built out next.

## Architecture at a glance

```
┌──────────────────────────────────────────────────────────┐
│  Interface     Studio UI · CLI · HTTP API · SDK          │
├──────────────────────────────────────────────────────────┤
│  Orchestration Orchestrator · Event bus · Plugin registry│
├──────────────────────────────────────────────────────────┤
│  Plugins       Format domains · Engine adapters · Utils   │
├──────────────────────────────────────────────────────────┤
│  Core          Memory · LLM providers · Tool runtime ·   │
│                Observability · Storage                    │
└──────────────────────────────────────────────────────────┘
```

**One rule:** the core imports nothing from `plugins/`. Plugins import
only `core-runtime`, `agent-sdk`, and `shared`. Plugins talk to each
other exclusively through the typed event bus.

### Where things live

| Layer | Path | Role |
|---|---|---|
| Apps | `apps/studio/` | Thin UI (React/Vite) |
| Core | `packages/core-runtime/` | Orchestrator, event bus, registry |
| Core | `packages/agent-sdk/` | Base classes + manifest schema |
| Core | `packages/memory/`, `packages/llm-providers/`, `packages/shared/` | Shared services |
| Domain | `plugins/format-domains/presentation-domain/` | Slides agents + Slidev content |
| Domain | `plugins/format-domains/document-domain/` | Word docs (in progress) |
| Engine | `plugins/engines/slidev-engine/` | Slidev adapter (`@slidev/cli`) |
| Engine | `plugins/engines/docx-engine/` | DOCX adapter (`docx` npm) |
| Tool | `plugins/engines/slidev-engine/src/tools/slidev-to-html/` | Single-file HTML util (git submodule, upstream: [LLYlab/slidev-to-html](https://github.com/LLYlab/slidev-to-html)) |

## Getting started

Requires **Node ≥ 22** and **pnpm** (via corepack):

```
corepack enable
pnpm install
```

This repo uses a git submodule for `slidev-to-html`. Clone with:

```
git clone --recurse-submodules <repo-url>
```

Already cloned without submodules?

```
git submodule update --init --recursive
```

Run the presentation domain (Slidev dev server):

```
pnpm slides
```

Build a static deck:

```
pnpm slides:build
```

Export to PDF / PPTX / PNG (requires Playwright chromium):

```
pnpm slides:export
```

## License

AGPL-3.0-only. See [LICENSE](./LICENSE). The `slidev-to-html` submodule is
MIT-licensed; its original license is preserved in
`plugins/engines/slidev-engine/src/tools/slidev-to-html/LICENSE`.
