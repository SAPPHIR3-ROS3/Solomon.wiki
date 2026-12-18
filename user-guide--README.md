# Portal: Using Solomon

Practical guides for running Solomon, configuring providers, and understanding where data lives on disk.

## Articles

| Article | Summary |
|---------|---------|
| [troubleshooting.md](user-guide--troubleshooting) | Startup, GUI, authentication, MCP, updates and safe diagnostics |
| [installation.md](user-guide--installation) | Install script, `go install`, `make build`, PATH setup |
| [configuration.md](user-guide--configuration) | `~/.solomon/config.toml`, web search engines, logs, `[tools]` legacy XML |
| [usage-and-commands.md](user-guide--usage-and-commands) | CLI modes, features, slash commands (incl. `/research`, `/export`, `/legacytools`, `/cursortools`) |
| [phone-and-remote-access.md](user-guide--phone-and-remote-access) | HTTPS, reverse proxies, Tailscale, blank screens and reload diagnostics on phones |
| [interface-and-terminal.md](user-guide--interface-and-terminal) | Mappa delle funzioni disponibili nella GUI, nella REPL o su entrambe |
| [image-previews.md](user-guide--image-previews) | Visual media artifacts, fractional previews, color settings and video posters |
| [terminal-setup.md](user-guide--terminal-setup) | Monospace font, ligatures, colors, pipes |
| [data-layout.md](user-guide--data-layout) | `~/.solomon` and workspace `.solomon` trees |
| [project-instructions.md](user-guide--project-instructions) | `AGENTS.md`, custom rules, system prompt injection |

## Suggested order

Read **configuration** first if you are setting up a provider or web search. Then **usage and commands** for REPL, CLI modes, and `/research`. Use **project instructions** if you rely on `AGENTS.md` or custom rules. Use **terminal setup** if output looks misaligned or you need plain/colorless logs. Finish with **data layout** when you need to find chats, plans, skills, research reports, or rules on disk.

## See also

- [Main documentation index](Home)
- [Architecture overview](architecture--overview)
- [MCP integration](architecture--mcp-integration)
