# Portal: Building & releasing

How to build, test, and tag Solomon from source.

## Articles

| Article | Summary |
|---------|---------|
| [wiki.md](development--wiki) | Single-source documentation: GitHub Wiki and Pages publishing |
| [contributing.md](development--contributing) | First contribution, local setup and pre-PR checks |
| [building-and-releases.md](development--building-and-releases) | `go vet`, build, release workflow, CI |
| [testing.md](development--testing) | Test layout, pyramid, helpers, when to mock |
| [site-performance.md](development--site-performance) | Pages build, offline renderer checks and website performance |
| [chat-performance.md](development--chat-performance) | In-app thread timings and reproducible navigation benchmark |
| [cookbook.md](development--cookbook) | Recipes: slash, tools, REPL, providers, Cursor |
| [ci-github-actions.example.yml](development/ci-github-actions.example.yml) | Example workflow: `--jsonl` stream and `--json` report |

## Suggested order

**Contributor**

1. [Contributing](development--contributing)
2. [Building and releases — Development checks](development--building-and-releases#development-checks)
3. [Testing](development--testing)
4. [Cookbook](development--cookbook) — for the kind of change you are making
5. [Overview](architecture--overview) — package map
6. Architecture article for the area (see [architecture portal](architecture--README))

## See also

- [Main documentation index](Home)
- [Startup and CLI](architecture--startup-and-cli)
