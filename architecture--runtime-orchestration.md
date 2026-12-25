# Runtime — orchestration

## Purpose

LLM turns, tool execution, persistence, MCP, checkpoints, nested subagents, and machine-output mode — everything in [`internal/agent/runtime/`](https://github.com/SAPPHIR3-ROS3/Solomon/tree/4c7e9c95b6d0330a62a711a632c31e584648ba3f/internal/agent/runtime) that is **not** the REPL editor. REPL wiring: [Runtime — REPL input](architecture--runtime-repl). Index: [Runtime hub](architecture--runtime).

## Lifecycle

```mermaid
sequenceDiagram
  participant Main as cmd/main
  participant RT as Runtime
  participant REPL as repl.Loop
  participant Turns as turns.go
  participant LLM as llm
  participant Tools as tools.Exec

  Main->>RT: NewRuntime InitMCP
  alt interactive
    Main->>RT: Run
    RT->>REPL: repl.Run
    REPL->>Turns: onUserMessage
  else exec
    Main->>RT: RunPromptOnce
    RT->>Turns: onUserMessage
  end
  loop until no tools
    Turns->>LLM: StreamAssistantTurn
    Turns->>Tools: execute tool batch (parallel where applicable)
    Turns->>RT: persistSession
  end
```

## Core and session I/O

| File | Key symbols |
|------|-------------|
| [`core.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/internal/agent/runtime/core.go) | `NewRuntime`, `RunPromptOnce`, `systemPrompt`, `persistSession`, `mutateSession` |
| [`deferred_chat_title.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/internal/agent/runtime/deferred_chat_title.go) | `scheduleDeferredChatTitleFinalize` after first turn with placeholder chat id |

`systemPrompt` chooses plan vs build templates, injects instructions, rules, tool dumps, MCP dump, legacy syntax. See [Plan vs build](architecture--plan-vs-build).

## Turn pipeline

| File | Key symbols |
|------|-------------|
| [`turns.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/internal/agent/runtime/turns.go) | `onUserMessage`, `onUserMessageWithAPIContent`, `runAgentTurns` |
| [`legacy.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/internal/agent/runtime/legacy.go) | `ResolveTurnInvocations`, legacy enable/force helpers |
| [`tool_print.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/internal/agent/runtime/tool_print.go) | Tool intent lines, legacy stream writer, model correction messages |
| [`exec.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/internal/agent/runtime/exec.go) | `execTool`, `toolEnv` |

Deep sequence: [Agent turn pipeline](architecture--agent-turn-pipeline).

### Nested subagent

[`nested.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/internal/agent/runtime/nested.go) runs an isolated stream for the `subagent` tool:

| Function | Behavior |
|----------|----------|
| `runNested` | Build-mode system prompt + task string |
| `runNestedWithSystem` | Custom `sysPromptPath` merged with inherited instructions |
| `buildNestedToolDump` | Build tools + MCP dump for nested context |

Returns consolidated text to the parent tool result. Background runs persist their subchat and can be stopped, cancelled, interrupted-and-resumed, or resumed later; see [Sessions and storage](architecture--sessions-and-storage). Wired from [`tools/subagent.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/internal/agent/tools/subagent.go).

Optional **`roleProvider`** / **`roleModel`** select a row from `[[roles.subagent]]` (discovered via `listSubAgents`); the nested stream uses that provider’s backend and model instead of the session defaults. Background subagents validate the role **before** persisting the subsession. See [Native tools — subagent roles](architecture--native-tools#subagent-roles).

## Deep research

[`researchmanager.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/internal/agent/runtime/researchmanager.go) binds
the native and deferred research tools to the shared asynchronous
`research.Manager`. It passes the runtime model, configuration, internal web
routers, and terminal output callbacks into each job. `deepResearch` returns a
job id immediately; progress and completion are emitted as deferred system
messages in interactive terminal mode, while machine-output mode keeps them
out of stdout. Status reads are snapshots and can safely run while the
background engine is updating a job. Full lifecycle and persistence: [Deep
research](research.md).

## MCP

| File | Key symbols |
|------|-------------|
| [`mcp.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/internal/agent/runtime/mcp.go) | `InitMCP`, project-root roots, expose the MCP catalog to `searchTools` and `orchestrate` |

Started asynchronously from `Run`. Detail: [MCP integration](architecture--mcp-integration).

## Checkpoints and instructions

| File | Key symbols |
|------|-------------|
| [`checkpoint.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/internal/agent/runtime/checkpoint.go) | `ApplyGotoCheckpoint`, coordinate edit staging restore |
| [`instructions.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/internal/agent/runtime/instructions.go) | `activateInstructionsFromAbsPath`, `activateInstructionsFromShellCommand` |

Checkpoints: [Checkpoints](architecture--checkpoints). Instructions: [Project instructions](user-guide--project-instructions).

## CI / machine output

| File | Key symbols |
|------|-------------|
| [`ci_run.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/internal/agent/runtime/ci_run.go) | `runPromptOnceCI`, `ciEmit`, `streamOptsCI`, exit metadata |

Active when `Runtime.EventSink` is set (`solomon exec --json` / `--jsonl`, run by the daemon in [`one_shot.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/internal/server/one_shot.go)). Schema: [`internal/agent/cievents/`](https://github.com/SAPPHIR3-ROS3/Solomon/tree/4c7e9c95b6d0330a62a711a632c31e584648ba3f/internal/agent/cievents). User guide: [Machine output](user-guide--usage-and-commands#machine-readable-output---json---jsonl).

## Cursor integration (runtime hooks)

| File | Role |
|------|------|
| [`cursor_sidecar.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/internal/agent/runtime/cursor_sidecar.go) | Ensure Node sidecar for Cursor API provider |
| [`cursor_native_display.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/internal/agent/runtime/cursor_native_display.go) | REPL lines for `solomon_cursor_tool_event` when native tools enabled |

Full design, HTTP API, bridge table, debug playbook: **[Cursor integration](architecture--cursor-integration)**.

## Updates and restart

| File | Role |
|------|------|
| [`update.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/internal/agent/runtime/update.go) | `refreshUpdateCheck`, `tryAutoUpdateInstall` (startup install + restart), `/update` |
| [`restart.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/internal/agent/runtime/restart.go) | `ErrRestartSolomon` — `/upgrade` triggers re-exec in `cmd` |

Backend: [`internal/updater/`](https://github.com/SAPPHIR3-ROS3/Solomon/tree/4c7e9c95b6d0330a62a711a632c31e584648ba3f/internal/updater).

## `onUserMessage` vs visible text

`onUserMessageWithAPIContent(visible, apiContent)` supports:

- `@` mention expansion (visible tags vs expanded file bodies)
- Forced `/skill:` (visible slash vs expanded skill body)

Both paths bump checkpoint, append user message, persist, then `runAgentTurns`.

## Extension points

| Change | Files |
|--------|-------|
| New native tool | `internal/agent/tools/` + [`exec.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/internal/agent/runtime/exec.go) env |
| Turn behavior | [`turns.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/internal/agent/runtime/turns.go) |
| Persist rules | [`core.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/internal/agent/runtime/core.go) `persistSession` |
| MCP wiring | [`mcp.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/internal/agent/runtime/mcp.go) |

## Related tests

| Area | Tests |
|------|-------|
| Turn loop / legacy | [`test/legacy_runtime_test.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/test/legacy_runtime_test.go), [`test/legacy_tools_test.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/test/legacy_tools_test.go) |
| Checkpoints | [`test/checkpoint_truncate_test.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/test/checkpoint_truncate_test.go), [`test/checkpoint_staging_test.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/test/checkpoint_staging_test.go) |
| CI events | [`test/cievents_test.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/test/cievents_test.go) |
| Deep research surfaces | [`test/web_surfaces_test.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/test/web_surfaces_test.go) |
| Tool display | [`test/tool_display_checkpoint_test.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/test/tool_display_checkpoint_test.go) |
| Instructions | [`test/instructions_test.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/test/instructions_test.go), [`test/instructions_prompt_test.go`](https://github.com/SAPPHIR3-ROS3/Solomon/blob/4c7e9c95b6d0330a62a711a632c31e584648ba3f/test/instructions_prompt_test.go) |

Full map: [Runtime hub — Debug playbook](architecture--runtime#debug-playbook).

## See also

- [Agent turn pipeline](architecture--agent-turn-pipeline)
- [LLM layer](architecture--llm-layer)
- [Native tools](architecture--native-tools)
- [Runtime hub](architecture--runtime)
