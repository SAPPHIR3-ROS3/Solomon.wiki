# Solomon documentation

The `docs/` tree is the single source for Solomon documentation, published independently to the [GitHub Wiki](https://github.com/SAPPHIR3-ROS3/Solomon/wiki) and the [Pages Wiki](https://sapphir3-ros3.github.io/Solomon/wiki/). Edit these source files rather than either generated mirror. See [publishing and local checks](development--wiki). Articles are grouped by topic into **portals** (folders). Each portal has an index page; articles end with a **See also** section for cross-links.

## Documentation map

| If you want to… | Start here |
|-----------------|------------|
| Diagnose startup, login or update failures | [Troubleshooting](user-guide--troubleshooting) |
| Contribute a change | [Contributing](development--contributing) |
| Install Solomon | [Installation and PATH](user-guide--installation) |
| First run and REPL basics | [Usage and commands — Quickstart](user-guide--usage-and-commands#quickstart) |
| Configure providers, MCP, web search | [Configuration](user-guide--configuration) |
| Run or inspect deep research | [Usage — `/research`](user-guide--usage-and-commands#research) · [Deep research architecture](architecture--research) |
| REPL, slash commands, CLI modes | [Usage and commands](user-guide--usage-and-commands) |
| Capire cosa si fa dalla GUI o dal terminale | [Interfaccia e terminale](user-guide--interface-and-terminal) |
| Find chats, plans, skills, exports on disk | [Data layout](user-guide--data-layout) |
| Automate in CI | [Machine output](user-guide--usage-and-commands#machine-readable-output---json---jsonl) · [GitHub Actions example](development/ci-github-actions.example.yml) |
| Compare capabilities | [Feature catalog](features) |
| What Solomon is and design tenets | [Overview](architecture--overview) |
| Contribute or debug internals | [Package index](architecture--package-index) · [Agent turn pipeline](architecture--agent-turn-pipeline) · [Tests](development--building-and-releases#tests-quick-reference) |

Development: [Testing](development--testing), [Cookbook](development--cookbook), [Recent improvements](development--recent-improvements) · Startup flow: [Startup and CLI](architecture--startup-and-cli#startup-flow)

## Portals

| Portal | Index | Topics |
|--------|-------|--------|
| **Using Solomon** | [user-guide/README.md](user-guide--README) | Configuration, CLI modes, terminal fonts/colors, on-disk layout |
| **Internals & design** | [architecture/README.md](architecture--README) | Packages, functions, runtime flows, tools, MCP, deep research |
| **Building & releasing** | [development/README.md](development--README) | `go vet` / test / build, release workflow |

## Suggested reading paths

**New user**

1. [Installation and PATH](user-guide--installation)
2. [Usage and commands — Quickstart](user-guide--usage-and-commands#quickstart)
3. [Installation and PATH — PATH setup](user-guide--installation#binary-location) — if `solomon` is not on PATH after `go install`
4. [Configuration](user-guide--configuration)
5. [Usage and commands](user-guide--usage-and-commands)
6. [Interfaccia e terminale](user-guide--interface-and-terminal) — dove trovare ogni operazione
7. [Terminal setup](user-guide--terminal-setup) — monospace font and colors
8. [Data layout](user-guide--data-layout)

**Backends without native tool calling**

1. [Configuration — `[tools]`](user-guide/configuration.md#tools-legacy-xml-tool-calling)
2. [Usage and commands — `/legacytools`](user-guide--usage-and-commands#legacytools)
3. [Agent turn pipeline — Legacy XML](architecture--agent-turn-pipeline#legacy-xml-tool-calling)

**Contributor or debugger**

Start with [Contributing](development--contributing) for setup and the pre-PR checklist.

1. [Package index](architecture--package-index) — every `internal/` and `cmd/` package
2. [Overview](architecture--overview) — design tenets and dependency graph
3. [Startup and CLI](architecture--startup-and-cli)
3. [Agent turn pipeline](architecture--agent-turn-pipeline)
4. [Runtime hub](architecture--runtime) — debug playbook
5. [Runtime — REPL input](architecture--runtime-repl) or [orchestration](architecture--runtime-orchestration) as needed
6. [Cursor integration](architecture--cursor-integration) — if using or debugging Cursor API provider
7. [Supporting packages](architecture--supporting-packages) — auth, tooloutput, updater, instructions
8. Continue through the [architecture portal](architecture--README) in listed order
9. [Testing](development--testing) and [Cookbook](development--cookbook) before landing changes

**CI / automation**

1. [Usage and commands — machine output](user-guide--usage-and-commands#machine-readable-output---json---jsonl)
2. [Startup and CLI](architecture--startup-and-cli)
3. [GitHub Actions example](development/ci-github-actions.example.yml)

**Maintainer**

1. [Building and releases](development--building-and-releases)

## Glossary

| Term | Meaning |
|------|---------|
| **Runtime** | `internal/agent/runtime.Runtime` — REPL, turns, persistence, MCP wiring |
| **Session** | `chatstore.Session` — messages, checkpoints, images, persisted as JSON under `~/.solomon/projects/<id>/chats/` |
| **Project id** | 64-char hex from canonical workspace root (`project.Resolve`) |
| **Plan / build mode** | `Runtime.Mode` — restricts native tools and system prompt (`plan` vs `build`) |
| **Legacy tools** | Optional `[tools].legacy` / `legacy_force` in config — text `<tool_calls>` XML when native function calling is missing or unreliable |
| **Slash command** | REPL line starting with `/` — handled by `agent.SlashDispatch` → `slash.Dispatch` → `commands` package |
| **APIContent** | Optional `chatstore.Message` field: visible transcript text vs payload sent to the LLM (e.g. `@` expansion, forced `/skill:`) |
| **Cursor sidecar** | Local Node OpenAI proxy for Cursor API provider — [Cursor integration](architecture--cursor-integration) |

## Featured articles

- [Feature catalog](features) — capabilities ranked by cross-agent fame, plus Solomon-only and distinctive features
- [Configuration](user-guide--configuration) — `config.toml`, web search, logs, legacy XML tools
- [Deep research](architecture--research) — asynchronous jobs, web routing, persistence, and surfaces
- [Terminal setup](user-guide--terminal-setup) — monospace font, ligatures, ANSI colors
- [Package index](architecture--package-index) — canonical package map with tiers
- [Overview](architecture--overview) — design tenets and dependency graph
- [Agent turn pipeline](architecture--agent-turn-pipeline) — LLM stream, tool loop, legacy XML

## See also

- [Overview](architecture--overview) — what Solomon is, early-release status, design tenets
- [Installation and PATH](user-guide--installation)
- [Usage and commands — Quickstart](user-guide--usage-and-commands#quickstart)
