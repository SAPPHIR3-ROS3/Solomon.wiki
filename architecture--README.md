# Portal: Internals & design

How Solomon is structured in Go: entry points, runtime loop, LLM layer, tools, persistence, and extension points.

## Articles

| Article | Summary |
|---------|---------|
| [overview.md](architecture--overview) | Design tenets, top-level package dependency graph |
| [package-index.md](architecture--package-index) | Canonical map of every `internal/` and `cmd/` package |
| [startup-and-cli.md](architecture--startup-and-cli) | `cmd/solomon/main.go`, wizard, project resolve |
| [server.md](architecture--server) | Detached local server, Vite development proxy, health endpoint |
| [runtime.md](architecture--runtime) | Runtime hub: package map, `Runtime` fields, debug playbook |
| [runtime-repl.md](architecture--runtime-repl) | Raw-mode editor, completion, `@` mentions, shell-first |
| [runtime-orchestration.md](architecture--runtime-orchestration) | Turns, tools, MCP, nested subagent, CI mode |
| [runtime-and-repl.md](architecture--runtime-and-repl) | Redirect to runtime hub articles |
| [agent-turn-pipeline.md](architecture--agent-turn-pipeline) | `runAgentTurns`, stream, tool execution, legacy XML, compaction |
| [plan-vs-build.md](architecture--plan-vs-build) | Modes, prompts, native tool sets, legacy syntax in templates |
| [llm-layer.md](architecture--llm-layer) | Streaming, params, images, stream integrity, legacy early stop |
| [native-tools.md](architecture--native-tools) | Tool router, plan/build tools, legacy XML parse and validation |
| [background-runs.md](architecture--background-runs) | Background scripts and shell processes, ports on localhost, logs |
| [mcp-integration.md](architecture--mcp-integration) | MCP config, manager, adapter, runtime wiring |
| [research.md](architecture--research) | Asynchronous deep research jobs, web routing, persistence, and GUI/terminal surfaces |
| [sessions-and-storage.md](architecture--sessions-and-storage) | `chatstore`, `project`, `paths` |
| [checkpoints.md](architecture--checkpoints) | Branching, goto, git OID sync |
| [skills-and-slash.md](architecture--skills-and-slash) | Skills registry, slash dispatch, commands |
| [cursor-integration.md](architecture--cursor-integration) | Cursor API sidecar: HTTP proxy, fail-closed, tool bridge, debug |
| [vault.md](architecture--vault) | Secret vault in `solomonh`, caller verification, persistent proxy CA (design) |
| [supporting-packages.md](architecture--supporting-packages) | Auth, tooloutput, search, instructions, updater, UX helpers |

## Suggested order

1. [overview.md](architecture--overview)
2. [package-index.md](architecture--package-index) — find the package you need
3. [startup-and-cli.md](architecture--startup-and-cli)
4. [runtime.md](architecture--runtime)
5. [runtime-orchestration.md](architecture--runtime-orchestration) or [runtime-repl.md](architecture--runtime-repl) depending on area
6. [agent-turn-pipeline.md](architecture--agent-turn-pipeline)
7. Remaining articles as needed for the area you are changing.

## See also

- [User guide portal](user-guide--README)
- [Building and releases](development--building-and-releases)
