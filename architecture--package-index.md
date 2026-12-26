# Package index

Canonical map of every Go package under `internal/` and `cmd/`, plus non-Go integration roots. Use this when you need to find where something lives before reading code.

**Tiers**

| Tier | Meaning |
|------|---------|
| Core | Entry, runtime loop, LLM, persistence — start here for turn/REPL bugs |
| Feature | Tools, slash, skills, MCP, checkpoints — behavior you extend |
| Support | Config, paths, UX helpers, search, auth plumbing |
| Integration | Cursor sidecar, updater, provider wizards |

Deep dives stay in linked articles; this file is the single checklist.

## Core

| Path | Role | Article |
|------|------|---------|
| `cmd/sandbox-worker/` | Sandbox process used when the parent binary is built with the race detector | [Plan vs build](architecture--plan-vs-build) |
| `cmd/solomon/` | Binary entry: CLI flags, wizard, `Runtime` bootstrap | [Startup and CLI](architecture--startup-and-cli) |
| `cmd/solomon/server/` | Detached local server lifecycle commands and log reader | [Local server](architecture--server) |
| `cmd/solomon/server/detach/` | Platform-specific process detachment for the local server | [Local server](architecture--server) |
| `cmd/solomon/debug/` | `solomon debug profile` command | [Profiling](development--profiling) |
| `cmd/solomonh/` | Privileged helper for managing the machine-wide agent permission policy; all helper code lives in this tree | [Agent permissions](user-guide--configuration#agent-permissions) |
| `cmd/solomonh/agentpermissions/` | Agent permission policy, protected storage, elevation and local test marker; Solomon reads the policy from here | [Agent permissions](user-guide--configuration#agent-permissions) |
| `cmd/solomonh/install/` | Protected installation of the signed or locally built helper, and verification against the signed release | [Agent permissions](user-guide--configuration#agent-permissions) |
| `cmd/solomonh/wfp/` | Windows Filtering Platform service run by the helper, and the client the web proxy uses | [Agent permissions](user-guide--configuration#agent-permissions) |
| `cmd/solomonh/vaultsvc/` | Secrets vault service in the helper: per-user vaults, protected daemon launch, caller verification | [Vault](architecture--vault) |
| `cmd/solomonh/vaultsvc/machosign/` | Ad-hoc signature with the hardened runtime for the macOS daemon copy | [Vault](architecture--vault#hardening) |
| `cmd/solomonh/service/` | Runs and installs the system service of the helper: Windows service, systemd unit, OpenRC script, start on request, launchd daemon | [Vault](architecture--vault) |
| `internal/acp/` | ACP transport, session lifecycle, model configuration and client integration | [ACP integration](user-guide--acp) |
| `internal/acp/bridge/` | `solomon acp`: relays stdio to the daemon and resumes sessions after it restarts | [ACP integration](user-guide--acp) |
| `internal/catalog/` | Model catalog of the configured providers, discovered and cached by the daemon | [LLM layer](architecture--llm-layer) |
| `internal/daemon/` | Client side of the daemon: state, discovery, start on demand, calls | [Local server](architecture--server) |
| `internal/daemon/console/` | Commands that run in the daemon and print in a terminal | [Startup and CLI](architecture--startup-and-cli) |
| `internal/daemon/release/` | Update state and actions of the daemon, for terminal clients | [Local server](architecture--server) |
| `internal/modelreasoning/` | Automatic provider reasoning capability decoding and model-scoped metadata cache | [ACP integration](user-guide--acp) |
| `internal/server/` | Local HTTP host: health, Vite reverse proxy, process lifecycle | [Local server](architecture--server) |
| `internal/server/editor/` | ACP server hosted by the daemon: sessions, prompts, permissions | [ACP integration](user-guide--acp) |
| `internal/server/customization/` | Customization HTTP APIs for rules, skills, models, and agents | [Local server](architecture--server) |
| `internal/server/httpx/` | Shared HTTP request decoding and response helpers | [Local server](architecture--server) |
| `internal/server/quota/` | Provider quota parsing and reset APIs | [Local server](architecture--server) |
| `internal/server/quota/announced/` | Announced ChatGPT reset tracking and source agreement | [Local server](architecture--server) |
| `internal/server/sleepinhibitor/` | Platform sleep inhibition during active runs | [Local server](architecture--server) |
| `internal/server/terminal/` | Terminal sessions, process adapters, and HTTP endpoints | [Local server](architecture--server) |
| `internal/server/clone/` | Git repository cloning and discovery of GitHub, Git credential helper, and SSH identities | [Local server](architecture--server) |
| `internal/guicustom/` | Local daemon client for chat-driven GUI customization without restarting sessions | [Local server](architecture--server#development-frontend) |
| `internal/agent/slash/` | Slash command dispatch (`dispatch.go`) | [Skills and slash](architecture--skills-and-slash) |
| `internal/agent/runtime/` | REPL, turns, session I/O, MCP init, Cursor hooks | [Runtime hub](architecture--runtime) |
| `internal/agent/filelocks/` | Registry of the files that running agents reserve or edit | [Native tools](architecture--native-tools#file-locks-between-agents) |
| `internal/agent/runs/` | Registry, logs and result delivery of background scripts and shell processes | [Background runs](architecture--background-runs) |
| `internal/agent/shellscope/` | Files that a shell command may change, read from its text | [Agent turn pipeline](architecture--agent-turn-pipeline#tool-call-batches) |
| `internal/agent/subagent/` | Active subagent registry and lifecycle tracking | [Runtime hub](architecture--runtime) |
| `internal/agent/runtime/btw/` | Transient `/btw` side questions and output buffering | [Agent turn pipeline](architecture--agent-turn-pipeline#btw-side-stream) |
| `internal/agent/runtime/btw/input/` | Terminal acquisition for `/btw` listener input | [Agent turn pipeline](architecture--agent-turn-pipeline#btw-side-stream) |
| `internal/agent/runtime/btw/listener/` | Streaming-time `/btw` trigger listener | [Agent turn pipeline](architecture--agent-turn-pipeline#btw-side-stream) |
| `internal/agent/runtime/turnloop/` | Agent turn loop: stream, tool exec, compaction, interrupt | [Agent turn pipeline](architecture--agent-turn-pipeline) |
| `internal/agent/runtime/toolbatch/` | Concurrent execution of requested native tool batches | [Agent turn pipeline](architecture--agent-turn-pipeline#tool-call-batches) |
| `internal/agent/runtime/repl/` | REPL loop, readline wiring | [Runtime — REPL](architecture--runtime-repl) |
| `internal/agent/runtime/repl/editor/` | Multiline raw-mode editor (keys, render, history, `@` picker) | [Runtime — REPL](architecture--runtime-repl) |
| `internal/agent/runtime/repl/replhl/` | Input syntax highlighting (`@`, shell lines) | [Runtime — REPL](architecture--runtime-repl) |
| `internal/agent/runtime/repl/shellhist/` | Shell command history for `!` replay | [Runtime — REPL](architecture--runtime-repl) |
| `internal/agent/runtime/repl/shelllex/` | Shell line lexer for highlighting/completion | [Runtime — REPL](architecture--runtime-repl) |
| `internal/agent/runtime/replcomplete/` | Tab completion (slash, `@`, paths) | [Runtime — REPL](architecture--runtime-repl) |
| `internal/agent/runtime/multiline/` | Bracket/quote-aware multiline terminal modes | [Runtime — REPL](architecture--runtime-repl) |
| `internal/llm/` | Streaming chat facade, usage, backend factory | [LLM layer](architecture--llm-layer) |
| `internal/llm/anthropic/` | Anthropic Messages API adapter | [LLM layer](architecture--llm-layer) |
| `internal/llm/apitype/` | Shared request/response type helpers | [LLM layer](architecture--llm-layer) |
| `internal/llm/images/` | Image part encoding for multimodal calls | [LLM layer](architecture--llm-layer) |
| `internal/llm/images/token/` | Image token encoding and `[img-N]` placeholder expansion | [LLM layer](architecture--llm-layer) |
| `internal/llm/promptparts/` | Prompt token split helpers for usage display | [LLM layer](architecture--llm-layer) |
| `internal/llm/ratelimit/` | Shared parsing of Claude rate-limit reset notices | [LLM layer](architecture--llm-layer) |
| `internal/llm/stream/` | OpenAI completion streaming (`StreamText`, `StreamAssistantTurn`) | [LLM layer](architecture--llm-layer) |
| `internal/llm/streamio/` | Stream read/write utilities | [LLM layer](architecture--llm-layer) |
| `internal/llm/transport/` | HTTP transport, retries, stream integrity | [LLM layer](architecture--llm-layer) |
| `internal/tokcount/` | Tiktoken `o200k_base` prompt estimates (messages, tools, vision) | [LLM layer](architecture--llm-layer) |
| `internal/chatquery/` | Read-only listing, search, statistics and SQL on saved chats | [Native tools](architecture--native-tools#finding-and-measuring-saved-chats) |
| `internal/chatstore/` | Chat persistence, legacy session migration, and media references | [Sessions and storage](architecture--sessions-and-storage) |
| `internal/database/` | SQLite schemas, connection reuse, event storage, and backups | [Sessions and storage](architecture--sessions-and-storage) |
| `internal/project/` | Project hex id, workspace root resolution | [Sessions and storage](architecture--sessions-and-storage) |
| `internal/paths/` | `~/.solomon` layout helpers | [Sessions and storage](architecture--sessions-and-storage) |
| `internal/config/` | TOML config load/merge | [Configuration](user-guide--configuration) |
| `internal/config/guisettings/` | GUI settings document and persistence | [Configuration](user-guide--configuration) |
| `internal/prompt/` | System prompt render (`RenderAgent`, `RenderChat`) | [Plan vs build](architecture--plan-vs-build) |
| `internal/prompt/templates/` | Embedded `.tmpl` defaults (copied to `~/.solomon/prompts/templates/` at runtime) | [Plan vs build](architecture--plan-vs-build), [Configuration](user-guide--configuration#prompt_templates-system-prompt-templates) |
| `internal/prompt/shellutils/` | OS-specific shell hints in templates | [Supporting packages](architecture--supporting-packages) |

## Feature

| Path | Role | Article |
|------|------|---------|
| `internal/agent/tools/` | Native OpenAI tools (plan/build), router `Exec` | [Native tools](architecture--native-tools) |
| `internal/agent/toolenv/` | `Env` struct — callbacks and deps passed into every tool | [Native tools](architecture--native-tools#toolenv) |
| `internal/agent/slash/` | Slash line parse and dispatch | [Skills and slash](architecture--skills-and-slash) |
| `internal/agent/commands/` | Slash command implementations | [Skills and slash](architecture--skills-and-slash) |
| `internal/agent/commands/connect/` | `/connect` provider wizard | [Startup and CLI](architecture--startup-and-cli) |
| `internal/agent/cievents/` | JSON/JSONL event schema for `exec --json` | [Runtime — orchestration](architecture--runtime-orchestration) |
| `internal/tooling/` | `Invocation` type, legacy `<tool_calls>` XML | [Native tools](architecture--native-tools) |
| `internal/sandbox/compile/` | Go source → WASM for `orchestrate` scripts | [Plan vs build](architecture--plan-vs-build) |
| `internal/sandbox/host/` | wazero host module, SDK RPC bridge | [Plan vs build](architecture--plan-vs-build) |
| `internal/sandbox/ipc/` | JSON line protocol for worker ↔ parent | [Plan vs build](architecture--plan-vs-build) |
| `internal/sandbox/parent/` | Spawn and drive `sandbox-worker` subprocess | [Plan vs build](architecture--plan-vs-build) |
| `internal/sandbox/run/` | wazero runtime, WASM module cache, `sdk.Parallel` branches and shared store | [Plan vs build](architecture--plan-vs-build) |
| `internal/sandbox/sdk/` | Script-facing API (`ReadFile`, `Shell`, …) | [Plan vs build](architecture--plan-vs-build) |
| `internal/sandbox/worker/` | `solomon sandbox-worker` serve loop | [Plan vs build](architecture--plan-vs-build) |
| `internal/tooloutput/` | Tool result truncation, compression, history cuts and spill to `temp/` | [Supporting packages](architecture--supporting-packages) |
| `internal/compression/` | JSON, log and search compressors ported from Headroom | [Agent turn pipeline](architecture--agent-turn-pipeline#tool-output-compression) |
| `internal/imagegen/` | Image generation through provider image APIs | [LLM layer](architecture--llm-layer) |
| `internal/videogen/` | Video generation through asynchronous video APIs and video model detection | [LLM layer](architecture--llm-layer) |
| `internal/widgets/pages/` | HTML pages for charts, forms, mockups, calculators, explainers and comparisons | [Sessions and storage](architecture--sessions-and-storage#ready-made-pages) |
| `internal/widgets/` | Chat widgets: hashed copies of media shown inside replies | [Sessions and storage](architecture--sessions-and-storage) |
| `internal/imagepreview/` | Fractional block image rendering | [Image previews](user-guide--image-previews) |
| `internal/mediaartifact/` | Media descriptors and persistent snapshots | [Image previews](user-guide--image-previews) |
| `internal/pdfinspect/` | PDF analysis, rendering, extraction, and editing with embedded PDFium WebAssembly | [Native tools](architecture--native-tools) |
| `internal/terminalmedia/` | Terminal media presentation, widget strips and carousel | [Image previews](user-guide--image-previews) |
| `internal/isolation/` | Native and OCI process isolation backends | [Usage permissions](architecture--usage) |
| `internal/gitrun/` | Git commands of the daemon, without repository programs outside the sandbox | [Usage permissions](architecture--usage) |
| `internal/usage/` | Usage levels and exact-action approvals | [Usage permissions](architecture--usage) |
| `internal/approvalwait/` | Context hook that reports when a tool call is waiting for a user approval | [Usage permissions](architecture--usage) |
| `internal/mcp/` | MCP client manager and OpenAI adapter | [MCP integration](architecture--mcp-integration) |
| `internal/cloak/` | Go-owned native CloakBrowser client and minimal official Playwright shim | [MCP integration](architecture--mcp-integration#native-cloakbrowser-fallback) |
| `internal/skills/` | Skill registry, install, search | [Skills and slash](architecture--skills-and-slash) |
| `internal/checkpoint/` | Checkpoint sequences, labels, goto | [Checkpoints](architecture--checkpoints) |
| `internal/checkpoint/staging/` | Byte snapshots for file restore | [Checkpoints](architecture--checkpoints) |
| `internal/filechanges/` | Git snapshots of files changed during a chat turn | [Checkpoints](architecture--checkpoints) |
| `internal/instructions/` | `AGENTS.md` / fallbacks loader | [Supporting packages](architecture--supporting-packages) |
| `internal/search/` | Legacy web search backends plus the internal Exa/Parallel router and monthly balance state | [Supporting packages](architecture--supporting-packages) |
| `internal/webfetch/` | Legacy HTTP fetch plus internal Exa/Parallel/native CloakBrowser fetch adapters and router | [Supporting packages](architecture--supporting-packages) |
| `internal/weblimit/` | Web backend rate-limit detection, reset handling, and browser suspensions | [MCP integration](architecture--mcp-integration) |
| `internal/webaccess/` | Web permission decisions for HTTP, browser, shell, MCP, and WebSocket traffic | [Agent permissions](user-guide--configuration#agent-permissions) |
| `internal/webbridge/` | Isolated local bridge that applies the web policy to browser and WebSocket traffic | [Agent permissions](user-guide--configuration#agent-permissions) |
| `internal/webbridge/tunnel/` | Policy-checked SOCKS5 tunnel for TCP and UDP, sandbox relay and SSH wrappers | [Usage](architecture--usage#non-http-protocols) |
| `internal/research/` | Research engine: asynchronous jobs, parsing, quality checks, LLM integration | [Deep research](architecture--research) |
| `internal/research/html/` | HTML rendering templates for research results | [Deep research](architecture--research) |
| `internal/roles/` | Manual subagent score catalog, table formatting, and role lookup | [Native tools](architecture--native-tools#subagent-roles) |
| `internal/roles/benchmarks/` | Disabled automatic benchmark score storage, refresh, and publishing | [Native tools](architecture--native-tools#subagent-roles) |
| `internal/roles/scoring/` | Disabled automatic benchmark normalization and aggregation helpers | [Native tools](architecture--native-tools#subagent-roles) |
| `internal/pathglob/` | Glob `**` matching for `find` | [Native tools](architecture--native-tools) |
| `internal/plan/` | Plan file read, write, sections, todos, status | [Plan vs build](architecture--plan-vs-build) |
| `internal/gitignore/` | `.gitignore` matcher for `find` | [Native tools](architecture--native-tools) |
| `internal/licenses/` | Embedded catalog of third-party licenses for `/license` and Settings → Licenses | [Supporting packages](architecture--supporting-packages#third-party-licenses) |
| `internal/atmention/` | `@` file/folder tags and picker scoring | [Runtime — REPL](architecture--runtime-repl) |
| `internal/docs/` | Embedded docs corpus, BM25 retrieval for `docsRetrieval` and `/docs` | [Supporting packages](architecture--supporting-packages) |
| `internal/bm25/` | BM25, BM25F and BM25+ ranking shared by docs, skill search and tool output compression | [Supporting packages](architecture--supporting-packages) |
| `internal/versionkey/` | Numeric version keys extracted from model and release names | [Supporting packages](architecture--supporting-packages) |
| `internal/vault/proxyca/` | Persistent proxy CA: per-user root and short-lived intermediates, Windows `LocalMachine\Root` store | [Vault](architecture--vault) |
| `internal/vault/` | Solomon client and protocol for the solomonh secrets vault, daemon cache, placeholders | [Vault](architecture--vault) |
| `internal/vault/vaultfile/` | Encrypted `secrets.vault` format, master password, export and import | [Vault](architecture--vault) |

## Support

| Path | Role | Article |
|------|------|---------|
| `internal/processconsole/` | Hidden Windows consoles for background rebuild commands and their subprocesses | [Building and releases](development--building-and-releases) |
| `internal/portrelay/` | Ports of sandboxed background processes on `localhost` | [Background runs](architecture--background-runs#ports) |
| `internal/processidentity/` | Process creation identity for safe lifecycle cleanup on Linux, macOS and Windows | [Building and releases](development--building-and-releases) |
| `internal/lifecycle/` | Linux, Windows and macOS daemon/client update coordination and recovery | [Building and releases](development--building-and-releases) |
| `internal/sourcebuild/` | Detached `make hot-install` coordinator for rebuilding a running Solomon from a source checkout | [Building and releases](development--building-and-releases#rebuild-from-inside-solomon) |
| `internal/logging/` | File logs under `~/.solomon/logs` | [Supporting packages](architecture--supporting-packages) |
| `internal/fifolock/` | Context-aware mutexes that serve waiters in arrival order | [Agent turn pipeline](architecture--agent-turn-pipeline#tool-call-batches) |
| `internal/support/` | Daemon-independent anonymous diagnostic report for `solomon support`; `launcher/` runs it as a separate process | [Local server](architecture--server#lifecycle) |
| `internal/musl/` | Tells musl systems such as Alpine from glibc ones, for the desktop asset and the browser | [Supporting packages](architecture--supporting-packages) |
| `internal/memoryprofile/` | Bounded anonymous memory metrics for the daemon and verified Solomon desktop processes | [Memory diagnostics](development--memory-diagnostics) |
| `internal/profiling/` | On-demand pprof captures of the daemon: HTTP handler and client | [Profiling](development--profiling) |
| `internal/systemlanguage/` | Detects the operating system language used as the default reply language | [Configuration](user-guide--configuration) |
| `internal/termcolor/` | Lipgloss palette, usage line, `NO_COLOR` | [Supporting packages](architecture--supporting-packages) |
| `internal/peercred/` | Process and user at the other end of a Unix socket | [Vault](architecture--vault) |
| `internal/childproc/` | Starts ordinary child processes when the daemon is hardened: with the user token on Windows, from the readable copy on Linux | [Vault](architecture--vault#hardening) |
| `internal/clipboard/` | Cross-platform image paste in REPL | [Supporting packages](architecture--supporting-packages) |
| `internal/programming/` | Language server command discovery, automatic server catalog, language identification, protocol message framing and suggested command line checkers and formatters | [Local server](architecture--server) |
| `internal/programming/broker/` | The daemon's single pool of language servers: agent queries, editor connections, approval and sandboxed start | [Native tools](architecture--native-tools#language-server) |
| `internal/programming/session/` | Persistent language server sessions shared by editors and the agent: document sync, unsaved buffers, queries, diagnostics and workspace edits | [Native tools](architecture--native-tools#language-server) |
| `internal/programming/textual/` | Approximate declarations, documentation, callers, implementations and name occurrences from source text, used without a language server | [Native tools](architecture--native-tools#text-fallback) |
| `internal/desktopgit/` | Machine-readable Git history and status parsing for the desktop bridge | [Supporting packages](architecture--supporting-packages) |
| `internal/title/` | Chat title slug and LLM refinement | [Supporting packages](architecture--supporting-packages) |
| `internal/modelsapi/` | List models from provider API | [Supporting packages](architecture--supporting-packages) |
| `internal/networkhttp/` | Refresh HTTP connection pools when system routes change and before retries | [Supporting packages](architecture--supporting-packages) |
| `internal/networkpolicy/` | Persist interface selection, identify network devices, and control Solomon access through interfaces and Tailscale MagicDNS | [Interface and terminal](user-guide--interface-and-terminal) |
| `internal/modelsdev/` | Development model catalog source and normalization | [Supporting packages](architecture--supporting-packages) |
| `internal/logo/` | ASCII banner | [Supporting packages](architecture--supporting-packages) |
| `internal/auth/anthropic/claude/` | Claude Sub OAuth, token refresh, shared SDK client and Claude Code version lookup/cache | [LLM layer](architecture--llm-layer) |
| `internal/auth/openai/codex/` | ChatGPT Sub OAuth, token refresh | [LLM layer](architecture--llm-layer) |
| `internal/auth/openai/codex/chat/` | Codex chat request shaping | [LLM layer](architecture--llm-layer) |
| `internal/auth/cursor/` | Cursor Sub OAuth, model catalog, direct Agent endpoint | [LLM layer](architecture--llm-layer#cursor-sub-direct-agent-connection) |
| `internal/auth/oauthutil/` | Shared OAuth browser and PKCE utilities | [Supporting packages](architecture--supporting-packages) |
| `internal/providersetup/` | Provider onboard during `/connect` | [Supporting packages](architecture--supporting-packages) |
| `internal/providerui/` | Provider connection bridge for the desktop UI | [Supporting packages](architecture--supporting-packages) |
| `internal/webfetch/` | HTTP client for fetching web content (cookie jar, user agent) | [Supporting packages](architecture--supporting-packages) |

## Integration

| Path | Role | Article |
|------|------|---------|
| `internal/integrations/claude/` | Official Claude SDK sidecar process and CLI login | [LLM layer](architecture--llm-layer) |
| `internal/integrations/cursor/` | Sidecar install paths, process manager, embed | [Cursor integration](architecture--cursor-integration) |
| `internal/integrations/cursor/agent/` | Cursor Agent SDK runtime wrapper (Go) | [Cursor integration](architecture--cursor-integration) |
| `internal/updater/` | GitHub release check, install, restart | [Supporting packages](architecture--supporting-packages) |
| `integrations/claude/` | Node.js sidecar for the official Claude Agent SDK (not Go) | [LLM layer](architecture--llm-layer) |
| `integrations/cursor/` | Node.js OpenAI-compatible proxy (not Go) | [Cursor integration](architecture--cursor-integration) |
| `test/` | Integration and unit tests (package `test`) | [Testing](development--testing) |

## `toolenv` — tool execution context

Native tools receive an [`Env`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/301805723c7704f08abfb33892f921c78f238497/internal/agent/toolenv/env.go) built by [`Runtime.toolEnv()`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/301805723c7704f08abfb33892f921c78f238497/internal/agent/runtime/exec.go). The type lives in `internal/agent/toolenv/`; `internal/agent/tools/env.go` re-exports it as `tools.Env` so handlers stay in the `tools` package without import cycles.

| Field | Set by runtime | Used for |
|-------|----------------|----------|
| `ProjHex`, `ProjRoot` | session project | Path resolution, spill paths |
| `Cfg` | loaded TOML | Web search merge, tool limits |
| `MCP` | `InitMCP` | `dispatchExternal` MCP calls |
| `RunNested`, `RunNestedWithSystem` | turn loop | `subagent` tool |
| `SetMode`, `CurrentMode` | REPL / tools | Plan vs build guards |
| `CheckpointStageProjAbs`, `CheckpointBeforeProjAbs`, `CheckpointRecordEdit`, `CheckpointCpSeq` | checkpoint hooks | `editFile` staging for `/goto` |
| `ActivateInstructionsFromAbsPath`, `ActivateInstructionsFromShellCommand`, `MergeInstructionBlock` | instructions loader | `readFile` / `shell` activating `AGENTS.md` |

When adding a tool that needs runtime state, extend `toolenv.Env` first, wire fields in `runtime/exec.go` `toolEnv()`, then read them from the handler in `internal/agent/tools/`.

## Alphabetical quick reference

| Path | Tier |
|------|------|
| `cmd/sandbox-worker/` | Core |
| `cmd/solomon/` | Core |
| `cmd/solomon/server/` | Core |
| `cmd/solomon/server/detach/` | Core |
| `cmd/solomonh/` | Core |
| `cmd/solomonh/agentpermissions/` | Feature |
| `cmd/solomonh/install/` | Integration |
| `cmd/solomonh/wfp/` | Feature |
| `cmd/solomonh/vaultsvc/` | Feature |
| `cmd/solomonh/vaultsvc/machosign/` | Support |
| `cmd/solomonh/service/` | Integration |
| `internal/agent/` | Core |
| `internal/agent/cievents/` | Feature |
| `internal/agent/commands/` | Feature |
| `internal/agent/commands/connect/` | Feature |
| `internal/agent/runtime/` | Core |
| `internal/agent/runtime/btw/` | Core |
| `internal/agent/runtime/btw/input/` | Core |
| `internal/agent/runtime/btw/listener/` | Core |
| `internal/agent/runtime/turnloop/` | Core |
| `internal/agent/runtime/multiline/` | Core |
| `internal/agent/runtime/repl/` | Core |
| `internal/agent/runtime/repl/editor/` | Core |
| `internal/agent/runtime/repl/replhl/` | Core |
| `internal/agent/runtime/repl/shellhist/` | Core |
| `internal/agent/runtime/repl/shelllex/` | Core |
| `internal/agent/runtime/replcomplete/` | Core |
| `internal/agent/slash/` | Feature |
| `internal/agent/toolenv/` | Feature |
| `internal/agent/tools/` | Feature |
| `internal/approvalwait/` | Feature |
| `internal/atmention/` | Feature |
| `internal/auth/anthropic/claude/` | Support |
| `internal/auth/openai/codex/` | Support |
| `internal/auth/openai/codex/chat/` | Support |
| `internal/bm25/` | Support |
| `internal/compression/` | Support |
| `internal/versionkey/` | Support |
| `internal/vault/proxyca/` | Support |
| `internal/vault/` | Feature |
| `internal/vault/vaultfile/` | Support |
| `internal/chatquery/` | Core |
| `internal/chatstore/` | Core |
| `internal/checkpoint/` | Feature |
| `internal/checkpoint/staging/` | Feature |
| `internal/childproc/` | Support |
| `internal/peercred/` | Support |
| `internal/clipboard/` | Support |
| `internal/config/` | Core |
| `internal/database/` | Core |
| `internal/desktopgit/` | Support |
| `internal/docs/` | Feature |
| `internal/fifolock/` | Support |
| `internal/filechanges/` | Feature |
| `internal/gitignore/` | Feature |
| `internal/licenses/` | Support |
| `internal/gitrun/` | Support |
| `internal/imagegen/` | Feature |
| `internal/videogen/` | Feature |
| `internal/instructions/` | Feature |
| `internal/integrations/claude/` | Integration |
| `internal/integrations/cursor/` | Integration |
| `internal/integrations/cursor/agent/` | Integration |
| `internal/llm/` | Core |
| `internal/llm/anthropic/` | Core |
| `internal/llm/apitype/` | Core |
| `internal/llm/images/` | Core |
| `internal/llm/images/token/` | Core |
| `internal/llm/promptparts/` | Core |
| `internal/llm/ratelimit/` | Core |
| `internal/llm/stream/` | Core |
| `internal/llm/streamio/` | Core |
| `internal/llm/transport/` | Core |
| `internal/logging/` | Support |
| `internal/logo/` | Support |
| `internal/mcp/` | Feature |
| `internal/musl/` | Support |
| `internal/memoryprofile/` | Support |
| `internal/profiling/` | Support |
| `internal/support/` | Support |
| `internal/support/launcher/` | Support |
| `internal/modelsapi/` | Support |
| `internal/modelsdev/` | Support |
| `internal/pathglob/` | Feature |
| `internal/pdfinspect/` | Feature |
| `internal/plan/` | Feature |
| `internal/paths/` | Core |
| `internal/project/` | Core |
| `internal/prompt/` | Core |
| `internal/prompt/shellutils/` | Core |
| `internal/providersetup/` | Support |
| `internal/providerui/` | Support |
| `internal/research/` | Feature |
| `internal/research/html/` | Feature |
| `internal/roles/` | Feature |
| `internal/roles/benchmarks/` | Feature |
| `internal/roles/scoring/` | Feature |
| `internal/search/` | Feature |
| `internal/server/` | Core |
| `internal/server/editor/` | Integration |
| `internal/acp/bridge/` | Integration |
| `internal/catalog/` | Core |
| `internal/daemon/` | Core |
| `internal/daemon/console/` | Core |
| `internal/daemon/release/` | Core |
| `internal/sandbox/compile/` | Feature |
| `internal/sandbox/host/` | Feature |
| `internal/sandbox/ipc/` | Feature |
| `internal/sandbox/parent/` | Feature |
| `internal/sandbox/run/` | Feature |
| `internal/sandbox/sdk/` | Feature |
| `internal/sandbox/worker/` | Feature |
| `internal/skills/` | Feature |
| `internal/sourcebuild/` | Support |
| `internal/systemlanguage/` | Support |
| `internal/termcolor/` | Support |
| `internal/title/` | Support |
| `internal/tokcount/` | Core |
| `internal/webaccess/` | Feature |
| `internal/webbridge/` | Feature |
| `internal/webbridge/tunnel/` | Feature |
| `internal/webfetch/` | Support |
| `internal/weblimit/` | Support |
| `internal/widgets/` | Feature |
| `internal/widgets/pages/` | Feature |
| `internal/tooling/` | Feature |
| `internal/tooloutput/` | Feature |
| `internal/updater/` | Integration |
| `integrations/claude/` | Integration |
| `integrations/cursor/` | Integration |
| `test/` | Integration |

## See also

- [Overview](architecture--overview) — design tenets and dependency graph
- [Supporting packages](architecture--supporting-packages) — support-package entry points
- [Cookbook](development--cookbook) — change recipes
