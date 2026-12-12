# Aether and Reverse (A&R)

Product release: **4.63** (SemVer metadata `4.63.0`). Future product versions advance only as 4.1, 4.2, etc. Production repository: [ecooorg/Aether_Reverse](https://github.com/ecooorg/Aether_Reverse); isolated evolution lab: [ecooorg/Evolution_Lab](https://github.com/ecooorg/Evolution_Lab).

The Aether Owner Console uses the authenticated private Worker chat; the composer never falls back to public GitHub Issues. The CLI exposes `environment-registry` for a read-only compatibility-runtime inventory, `compatibility-knowledge` for the sourced Windows/Linux/Mac/Android knowledge base, and `unified-preservation --input FILE` for conservative cross-family L0–L3 oracle reporting. The Aether PWA includes an evidence-backed [Evolution Readiness dashboard](./aether-ui/readiness.html); it is diagnostic-only.

Canonical repositories: production Reverse/Aether is maintained in [ecooorg/Aether_Reverse](https://github.com/ecooorg/Aether_Reverse); isolated evolution experiments live in [ecooorg/Evolution_Lab](https://github.com/ecooorg/Evolution_Lab). Changes in the lab do not deploy to or mutate production.

This repository contains two cooperating systems.

**Reverse** is a compact, local-first analysis core for software investigation and optimization experiments. It ships a CLI and a standalone Model Context Protocol (MCP) stdio server, and focuses on deterministic observations, repeatable interleaved benchmarks, behavior checks and typed, hash-chained research evidence. It does not embed an AI planner and does not reimplement specialist reverse-engineering tools.

**Aether** is an optional Python 3.12 cognitive subsystem that works with Reverse. It keeps persistent memory and a truth-valued knowledge graph, talks to its owner through an authenticated private Worker chat (with a separate legacy Issues integration), consolidates memory nightly, and contains a guarded pipeline for autonomous source evolution that is **currently disabled**.

> **Project status (4.63.0; Package 3 verified; Package 4 in progress — bounded compatibility and input-safety work; Package 5 bounded stateless MCP slice implemented, with remaining acceptance work transferred to Package 6; Package 6 in progress):** Reverse patches A–P are complete (Patch P closed at 1.5.22). Partial: **Patch Q** remains partial. The authoritative product version, GROUND/TRACE phase status, verification evidence and open limitations are maintained in [Roadmap → Status at a glance](docs/ROADMAP.md#status-at-a-glance). Read [CAPABILITIES.md](docs/CAPABILITIES.md) before relying on any result. GROUND writes remain shadow-only; autonomous evolution remains disabled.

## Contents

- [Requirements](#requirements) · [Install from source](#install-from-source) · [Quick start](#quick-start)
- [MCP connection](#mcp-connection)
- [Design principles](#design-principles)
- [Aether](#aether) · [Owner Console](#owner-console)
- [Roadmap and stages](#roadmap-and-stages)
- [How changes are delivered](#how-changes-are-delivered) · [CI diagnostics](#ci-diagnostics)
- [Repository layout](#repository-layout) · [Documentation](#documentation) · [License](#license)

## Requirements

- Node.js 22 or newer and npm.
- Optional: `ps` on Unix-like systems for process inventory and sampling.
- For Aether runtime: Python 3.12 and `pip install -r aether/requirements.lock`; development/test tools are isolated in `aether/requirements-dev.txt`. Aether adds no npm runtime dependencies.

No Ghidra, Frida, Rizin, GDB, perf, eBPF, ETW, Instruments or native compiler is required for the built-in Reverse features. External engines are reported as available only when they are actually detected.

## Install from source

```bash
git clone https://github.com/ecooorg/Aether_Reverse.git
cd Aether_Reverse
npm ci
npm run build
npm test
npm link
reverse --help
```

Run without linking: `node dist/cli-main.js --help`. The repository's own verification runs in GitHub Actions; see [How changes are delivered](#how-changes-are-delivered).

## Quick start

```bash
# Inspect a native executable header (ELF, PE, Mach-O)
reverse binary ./path/to/program --json

# Inventory source files and textual imports
reverse source ./my-project --json

# Read direct npm dependencies
reverse dependencies ./my-project --json

# List visible processes, then sample one for 3 seconds
reverse processes --limit 100 --json
reverse profile 1234 --duration 3000 --interval 250 --json

# Benchmark a command (no shell; one --arg per argument)
reverse benchmark --command node --arg ./script.js --repeat 5 --timeout 30000 --json

# Check a command's exact output against an expected-values JSON file
reverse validate --command node --arg ./script.js --expected ./expected.json

# Check local runtime and storage readiness, list analyzers
reverse doctor
reverse analyzers

# Start the MCP server
reverse mcp
```

Other command groups: `compare`, `hotspots`, `fixtures`, `workspace`, `decide`, `javascript`, `dotnet`, `wasm`, `android`, `setup`, `mcp-http`, the legacy analyzers `analyze-legacy-windows`, `analyze-legacy-linux`, `analyze-legacy-mac`, and `query-knowledge` (Patch Q, partial). Run `reverse --help` for the full list.

Output is always JSON (`--json` is accepted and has no effect). Reverse stores evidence and benchmark artifacts under `~/.reverse`; set `REVERSE_HOME` to choose another directory and `REVERSE_EXEC_TIMEOUT_MS` to change the timeout of helper executables (`ps`, `tasklist`, `powershell`).

## MCP connection

Reverse implements the MCP JSON-RPC stdio transport. The exact tool list is generated into [MCP.md](docs/MCP.md) and checked against `tools/list` by CI (currently **78 tools**): process inspection, interleaved benchmark suites, stored baselines, typed evidence, hash-chained research sessions with hypothesis promotion and artifact linking, static analysis and provider tools, the controlled optimization loop, runtime analyzers, and the legacy Windows, Linux, Mac and Android analyzers plus the partial unified compatibility tools. MCP prompts and resources are served too, and an optional token-gated HTTP transport exists (see MCP.md).

Command-running tools are refused unless the server starts with `REVERSE_MODE=CONTROLLED_EXECUTION` and a `REVERSE_COMMAND_ALLOWLIST`. Process inventory supports offset pagination; tool results are capped at 1 MiB.

```json
{
  "mcpServers": {
    "reverse": {
      "command": "node",
      "args": ["/absolute/path/to/reverse/dist/mcp-server.js"]
    }
  }
}
```

The server writes protocol messages to stdout. Do not add logging to stdout; diagnostics belong on stderr.

## Design principles

1. The model proposes hypotheses; Reverse reports observations and measurements.
2. Findings carry status, timestamp, host, coverage, limitations and evidence references.
3. External analysis engines are providers, never silently simulated.
4. Commands execute locally. Reverse does not upload inspected binaries and makes no network calls from its core.
5. Reverse never modifies the original target. Changes apply only to isolated workspace copies, under `CONTROLLED_EXECUTION` with an explicit `confirm: true`. Benchmark and validation commands execute user-supplied commands with the current user's permissions; over MCP they are off unless the mode and allowlist are set.
6. A timing improvement is not proof of semantic equivalence.
7. Analogies and AI guesses are hypotheses, kept apart from facts and promoted only by same-session validation or benchmark evidence.
8. The legacy track is for open-source software or software whose developers and rights holders consent; see [SECURITY.md](docs/SECURITY.md).
9. Uncertainty is reported, not hidden: a result the traces do not determine is reported as undetermined or partial.

## Aether

Aether is a Python subsystem isolated from the Reverse runtime; it reaches Reverse only through a narrow CLI bridge.

| Part | What it does | Where |
|---|---|---|
| Cognitive loop | Pulse every 30 minutes and on owner messages; codelets compete for a small global workspace | `aether/core/` |
| Memory | Letta-style CoreMemory (persona, owner context, focus) with guarded edits, plus a SQLite archive of episodes and reflections | `aether/core/memory.py`, `aether/memory/` |
| Knowledge graph | Hypergraph with strength and confidence per edge, activation spreading, conflict protection for confident facts | `aether/core/hypergraph.py` |
| Homeostasis | Four drives (curiosity, coherence, efficiency, Reverse mastery) | `aether/core/homeostasis.py` |
| Sleep | Nightly consolidation, source indexing and optional model reflection | `aether/core/sleep_engine.py` |
| Model access | Gemini cascades with per-pulse call and token limits; explicit, owner-requested web research through a reader service | `aether/llm/`, `aether/skills/` |
| Reverse bridge | Allowlisted Reverse commands only (`doctor`, `analyzers`, `--help` today) | `aether/bridge/` |
| Evolution pipeline | Hypothesis → Critic → isolated worktree → disposable Docker sandbox (no network, no secrets) → fast-forward push → explicit remote gates → automatic revert on failure. **Disabled** | `aether/core/evolution.py`, `scripts/`, `.github/workflows/aether_*.yml` |

**Talking to Aether.** Use the private chat in the Owner Console (GitHub OAuth, encrypted messages) or comment on the Aether Issue conversation. Commands: `/status`, `/sleep`, `/graph [query]`, `/experiment [goal]`, `/why <path>` (read-only Git-history inventory; attribution remains undetermined without benchmark evidence); any other text goes through the cognitive pulse and is answered with Gemini using the primary `GEMINI_API_KEY` and ordered fallbacks `GEMINI_API_KEY_4`…`GEMINI_API_KEY_9`. Only the repository owner can trigger processing. Issues in a public repository are public; use the private chat for anything sensitive. Details: [Chat guide](docs/AETHER_CHAT_GUIDE.md).

**Run locally.**

```bash
python3.12 -m venv .venv && . .venv/bin/activate
pip install -r aether/requirements.txt
python -m aether.main --mode status
python -m aether.main --mode pulse --dry-run --stimulus /status
pytest -q tests/aether tests/reverse
```

**Evolution safety posture.** Evolution is limited to a narrow allowlist of analysis, benchmark and provider source files, one changed file per candidate, a protected ring that Aether can never modify (its own core, storage, configuration, workflows and tests), a Critic score threshold, an isolated sandbox and remote gates that must pass for the exact candidate commit. It remains off until a failing-check rollback drill and a model-generated candidate trial succeed. See [Evolution protocol](docs/AETHER_EVOLUTION.md) and [Operations](docs/AETHER_OPERATIONS.md) (required secrets, variables and permissions).

**Current Aether capabilities and limitations.** The knowledge graph, measurements, drives, shadow codelets, TRACE provenance and evolution safeguards have advanced beyond the original baseline. The exact delivered scope, open acceptance gates and known limitations are maintained only in [docs/ROADMAP.md](docs/ROADMAP.md) and [docs/CAPABILITIES.md](docs/CAPABILITIES.md).

## Owner Console

A static, installable PWA deployed through GitHub Pages and a Cloudflare Worker. It shows the conversation and recent Actions runs. The Worker authenticates the owner through GitHub OAuth, stores AES-GCM encrypted messages in a private KV namespace, and forwards them to Aether through Actions; no token or model key is exposed to the page. See [Owner Console guide](docs/AETHER_UI.md) and [Worker deployment](aether-api/README.md).

## Roadmap and stages

The single source of truth for product version, GROUND/TRACE phase status, verification evidence, next actions and open limitations is [docs/ROADMAP.md](docs/ROADMAP.md). Stage specifications and phase journals describe contracts and implementation plans; they do not override the roadmap status.

## How changes are delivered

R&A development is delivered in four ordered packages from [NEXT.md](NEXT.md). Assistants complete all executable product changes and the maximum feasible verification iterations in the active package, then close it only after required CI is green on the exact final `main` SHA. Product changes land directly on `main`; branches are reserved for isolated tests and experiments. New work is appended to `NEXT.md`.

AI assistants deliver changes through the connected GitHub integration using small atomic commits and fast-forward updates guarded by the expected SHA. Independent or not-yet-validated work uses short-lived branches and pull requests; safe, small changes may land directly on `main`. Force-push, history rewriting, ZIP archives and manual copying by the owner are not used. Safety comes from automated tests, structure checks, disabled-by-default or shadow-mode features, backward-compatible migrations and fix-forward or revert after a red run. The owner works from GitHub's website and has no local terminal, so every check that matters is encoded in tests and workflows. The full rules for assistants are in [AGENTS.md](AGENTS.md).

Verification workflows: **Capabilities** (build, tests and the capability suite; one Linux job per push, full Linux/macOS/Windows matrix by hand), **Structure**, **Supply chain**, **Aether CI** (Python tests, Docker sandbox build and smoke test) and the manual **Nightly Full Verification** and **Mutation testing**.

## CI diagnostics

All established workflows publish a ZIP artifact with detailed logs and a separate `AI-DEBUG-SUMMARY.md`, including on failed runs. The summary prioritizes concrete compiler, runtime and assertion evidence, lists test names, command lines, file and line references, stack context, capability failures and JUnit failures, and redacts recognized secret-like values. Give it to an AI assistant to diagnose most failures without the full archive. See [GITHUB.md](docs/GITHUB.md) for artifact contents and limitations.

## Repository layout

```
src/                Reverse TypeScript product
tests/              Reverse tests, capability suite and quality gates
tests/aether/       Aether Python tests          tests/reverse/   Bridge tests
aether/             Aether subsystem: core, llm, storage, comms, bridge, skills, config, state, memory
aether-api/         Cloudflare Worker (authenticated chat API)
aether-ui/          Owner Console PWA
scripts/            Operational scripts (evolution rollback)
docs/               Documentation
.github/workflows/  CI, Aether runtime and deployment workflows
```

Nested directories are permitted by policy; GROUND G0-10 and the nested-tooling acceptance are done. Follow the current tooling and path constraints in AGENTS.md before adding nested product files.

## Documentation

| Topic | Document |
|---|---|
| Rules for AI assistants | [AGENTS.md](AGENTS.md) |
| Roadmap and current status | [docs/ROADMAP.md](docs/ROADMAP.md) |
| Architecture (implemented vs planned) | [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) |
| Capabilities and limitations | [docs/CAPABILITIES.md](docs/CAPABILITIES.md) |
| Security model | [docs/SECURITY.md](docs/SECURITY.md) |
| MCP tool contract | [docs/MCP.md](docs/MCP.md) |
| Benchmark methodology | [docs/BENCHMARKS.md](docs/BENCHMARKS.md) |
| CI, workflows and diagnostics | [docs/GITHUB.md](docs/GITHUB.md) |
| Audit log (newest first) | [docs/AUDIT.md](docs/AUDIT.md) |
| Aether architecture, evolution, operations, chat, console | [docs/AETHER_ARCHITECTURE.md](docs/AETHER_ARCHITECTURE.md), [docs/AETHER_EVOLUTION.md](docs/AETHER_EVOLUTION.md), [docs/AETHER_OPERATIONS.md](docs/AETHER_OPERATIONS.md), [docs/AETHER_CHAT_GUIDE.md](docs/AETHER_CHAT_GUIDE.md), [docs/AETHER_UI.md](docs/AETHER_UI.md) |
| TRACE concept | [docs/TRACE.md](docs/TRACE.md) |
| GROUND stage (Russian) | [Specification](docs/AETHER_GROUNDING_SPEC.md), [Roadmap](docs/AETHER_GROUNDING_ROADMAP.md) |
| TRACE stage (Russian) | [Specification](docs/AETHER_TRACE_SPEC.md), [Roadmap](docs/AETHER_TRACE_ROADMAP.md) |
| Motivation and Research Goals (Russian) | [Approved specification](docs/AETHER_MOTIVATION.md) |

New contributors and assistants: read [AGENTS.md](AGENTS.md), then *Status at a glance* in the roadmap.

## License

MIT (see `package.json`).


Aether readiness is measured in evidence-backed verification iterations: see [Iteration Readiness](docs/ITERATION_READINESS.md).
