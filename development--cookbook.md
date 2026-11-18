# Cookbook

Step-by-step recipes for common changes. Each lists files, order, tests, and docs. Testing detail: [Testing](development--testing). Package context: [architecture portal](architecture--README).

## Add a slash command

1. Implement handler in [`internal/agent/commands/`](https://github.com/SAPPHIR3-ROS3/Solomon/tree/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/commands) (new file or existing).
2. Register in [`builtin_slash.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/commands/builtin_slash.go) (`Registry` entry with names + help text).
3. Ensure [`help.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/commands/help.go) lists it (sorted catalogue for `/help`).
4. Wire callbacks on [`commands.Deps`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/commands/deps.go) if the command needs runtime state — set in [`slash_deps.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/runtime/slash_deps.go).
5. Optional: first-arg completion in [`replcomplete/slash_args.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/runtime/replcomplete/slash_args.go).
6. Test: [`test/slash_dispatch_test.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/test/slash_dispatch_test.go) using [`testDeps`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/test/helpers_test.go).
7. Docs: [Usage and commands](user-guide--usage-and-commands) if user-facing.

**Do not** parse slash lines outside [`slash/dispatch.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/slash/dispatch.go).

## Add a native tool (plan or build)

1. Implement tool in [`internal/agent/tools/`](https://github.com/SAPPHIR3-ROS3/Solomon/tree/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/tools) (handler func).
2. Register OpenAI schema in [`params.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/tools/params.go) for the right `Mode`(s).
3. Route execution in [`exec.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/tools/exec.go) (mode guards, `switch` on tool name).
4. If the tool needs env/context, extend [`toolenv/env.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/toolenv/env.go), wire fields in [`runtime/exec.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/runtime/exec.go) `toolEnv()`, read from handler via `tools.Env` alias ([`tools/env.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/tools/env.go)).
5. Optional: plan/build dump strings in `dump_*.go` if the tool should appear in system prompt listings.
6. Test: new or extended file in [`test/`](https://github.com/SAPPHIR3-ROS3/Solomon/tree/fea1d3ecf05526ca8cf953ef024b512af095ba5d/test) with `t.TempDir()` for filesystem tools.
7. Docs: [Native tools](architecture--native-tools), [Plan vs build](architecture--plan-vs-build) if mode-specific.

MCP tools are separate — configure `mcp.json`, not this path ([MCP integration](architecture--mcp-integration)).

## Change the agent turn loop or legacy XML

1. Stream loop: [`internal/agent/runtime/turns.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/runtime/turns.go).
2. Native vs legacy resolution: [`legacy.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/runtime/legacy.go).
3. Terminal tool lines / legacy stream writer: [`tool_print.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/runtime/tool_print.go).
4. XML parse/stream: [`internal/tooling/`](https://github.com/SAPPHIR3-ROS3/Solomon/tree/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/tooling).
5. Test: [`legacy_runtime_test.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/test/legacy_runtime_test.go), [`legacy_tools_test.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/test/legacy_tools_test.go).
6. Docs: [Agent turn pipeline](architecture--agent-turn-pipeline).

Preserve: fail-closed stream integrity ([`llm/stream/completion.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/llm/stream/completion.go)), SIGINT cancel via `WithCancelCause`.

## Modify REPL input or tab completion

1. Keys/buffer: [`repl/editor/read.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/runtime/repl/editor/read.go).
2. Redraw: [`repl/editor/refresh.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/runtime/repl/editor/refresh.go).
3. Loop dispatch: [`repl/loop.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/runtime/repl/loop.go).
4. Completion: [`replcomplete/`](https://github.com/SAPPHIR3-ROS3/Solomon/tree/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/runtime/replcomplete) + wiring [`replcomplete_runtime.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/runtime/replcomplete_runtime.go).
5. Add test exports in [`editor/editorhistory.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/runtime/repl/editor/editorhistory.go) if needed.
6. Test: [`repl_editor_test.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/test/repl_editor_test.go), [`repl_complete_*_test.go`](https://github.com/SAPPHIR3-ROS3/Solomon/tree/fea1d3ecf05526ca8cf953ef024b512af095ba5d/test).
7. Docs: [Runtime — REPL input](architecture--runtime-repl).

## Add a web search engine

1. Implement [`search.Engine`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/search/engine.go) in new file under [`internal/search/`](https://github.com/SAPPHIR3-ROS3/Solomon/tree/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/search).
2. Register in [`web_search.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/tools/web_search.go) and config keys.
3. Test: focused test with HTTP stub if the engine calls the network.
4. Docs: [Configuration — web search](user-guide--configuration), [Supporting packages](architecture--supporting-packages).

## Change deep research

1. Job lifecycle and record snapshots: [`internal/research/job.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/research/job.go) and [`types.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/research/types.go).
2. Engine rounds, extraction, and report rendering: [`internal/research/engine.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/research/engine.go) and [`html/`](https://github.com/SAPPHIR3-ROS3/Solomon/tree/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/research/html).
3. Runtime/native/slash surfaces: [`researchmanager.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/runtime/researchmanager.go), [`deep_research.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/tools/deep_research.go), and [`research.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/commands/research.go).
4. Keep status reads independent from background mutations; test the runtime and web adapters through [`test/web_surfaces_test.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/test/web_surfaces_test.go) and run the Linux `-race` command before committing.
5. Docs: [Deep research](architecture--research), [Usage — `/research`](user-guide--usage-and-commands#research), [Configuration](user-guide--configuration#deep-research), and [Data layout](user-guide--data-layout#deep-research-files).

## Add or change an LLM provider path

1. Provider config: [`internal/config/`](https://github.com/SAPPHIR3-ROS3/Solomon/tree/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/config), wizard [`commands/connect/`](https://github.com/SAPPHIR3-ROS3/Solomon/tree/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/commands/connect).
2. Backend factory: [`internal/llm/factory.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/llm/factory.go).
3. Protocol adapter: `openai_backend.go` or `anthropic_*.go`.
4. OAuth (ChatGPT Sub): [`internal/auth/openai/codex/`](https://github.com/SAPPHIR3-ROS3/Solomon/tree/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/auth/openai/codex), [`providersetup/`](https://github.com/SAPPHIR3-ROS3/Solomon/tree/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/providersetup).
5. Test: `httptest` — see [`api_resilience_*_test.go`](https://github.com/SAPPHIR3-ROS3/Solomon/tree/fea1d3ecf05526ca8cf953ef024b512af095ba5d/test), [`provider_auth_test.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/test/provider_auth_test.go).
6. Docs: [Configuration](user-guide--configuration), [LLM layer](architecture--llm-layer).

## Cursor sidecar / bridge change

1. Go process/install: [`internal/integrations/cursor/`](https://github.com/SAPPHIR3-ROS3/Solomon/tree/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/integrations/cursor).
2. Node proxy: [`integrations/cursor/src/`](https://github.com/SAPPHIR3-ROS3/Solomon/tree/fea1d3ecf05526ca8cf953ef024b512af095ba5d/integrations/cursor/src) — especially [`legacy.ts`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/integrations/cursor/src/legacy.ts), [`chat.ts`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/integrations/cursor/src/chat.ts).
3. Runtime hooks: [`cursor_sidecar.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/runtime/cursor_sidecar.go), [`cursor_native_display.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/internal/agent/runtime/cursor_native_display.go).
4. Rebuild embed: `go run scripts/cursor_bundler.go build && bundle` (or `make build`).
5. Test: Go [`stream_cursor_tool_test.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/fea1d3ecf05526ca8cf953ef024b512af095ba5d/test/stream_cursor_tool_test.go); TS `make cursor-proxy-test`.
6. Docs: [Cursor integration](architecture--cursor-integration) — update tool bridge table if aliases change.

## Docs change checklist

1. Update the architecture or user article for the behavior change.
2. Add or link tests in the article if non-obvious.
3. Run `make check-docs` (markdown links, anchors, cited paths, package index).

Design rationale stays in **architecture** articles; there is no separate ADR folder.

## See also

- [Testing](development--testing)
- [Building and releases](development--building-and-releases)
- [Runtime hub](architecture--runtime)
