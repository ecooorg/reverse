# AGENTS.md — rules for AI assistants working on this repository

This repository holds three things, and these rules apply to every assistant that changes any of them:

1. **Reverse** — a compact, local-first analysis core (TypeScript, CLI plus MCP stdio server) that gives an AI research agent verifiable facts about programs and processes.
2. **Aether** — an optional Python 3.12 cognitive subsystem (`aether/`) with persistent memory, a truth-valued knowledge graph, an owner chat (Issues and a private Cloudflare-hosted PWA) and a guarded, currently disabled, autonomous evolution pipeline.
3. **The delivery machinery** — GitHub Actions workflows, the Owner Console (`aether-ui/`) and the chat Worker (`aether-api/`).

Last reviewed against product version **4.63.0**. Production repository: `ecooorg/Aether_Reverse`; isolated evolution research repository: `ecooorg/Evolution_Lab`. The authoritative package queue is root `NEXT.md`; the dependency-aware inventory and verification contract are in `docs/PRODUCT_AND_ITERATION_PLAN.md` and `docs/ITERATION_READINESS.md`. If this file and `docs/ROADMAP.md` disagree about status, the roadmap wins and this file must be fixed in the same change.

## 1. Orientation: read before you change anything

Repository identity: this checkout is production `ecooorg/Aether_Reverse`. The separate experimental repository is `ecooorg/Evolution_Lab`; its changes do not constitute production releases.

0. `archive/` is frozen: its files are named `NAME_arch.EXT`, are never edited or deleted, and are read only when a task needs old wording (owner rule, 2026-12-11). Read `docs/INDEX.md` first: it names the one authoritative document per topic and the documentation rules (size limits, one entry per release, delete instead of archive). `tests/aether/test_docs_budget.py` enforces them.
1. Read `docs/ROADMAP.md` from the top. *Status at a glance* gives the current version, what is finished, what is open and the next concrete step. Reverse product patches A–P are done and Q is partial; further Reverse work is maintenance or scoped deepening of recorded Q residuals. Aether work follows two approved stages, each with its own plan (see section 11): **GROUND** (measurements and a graph built on real data) and **TRACE** (calibrated retrodiction, evolution safety and the launch of autonomous evolution).
2. Then read what your task touches:
   - Reverse code: `docs/ARCHITECTURE.md` (implemented versus planned), `docs/CAPABILITIES.md` (what really works), `docs/MCP.md`, `docs/SECURITY.md`, and the newest audit at the top of `docs/AUDIT.md`.
   - Aether code: `docs/AETHER_ARCHITECTURE.md`, `docs/AETHER_EVOLUTION.md`, `docs/AETHER_OPERATIONS.md`, `docs/AETHER_CHAT_GUIDE.md`, `docs/AETHER_UI.md`, `aether/AETHER.md`.
   - Stage work: the stage specification and roadmap named in section 11.
3. The approved product tracks remain Reverse maintenance/Q-residual deepening, GROUND and TRACE. These are scope boundaries; the ordered package sequence is defined by `NEXT.md`. Within the active package, assistants must maintain a broad, dependency-aware parallel work plan and implement independent modules, tools, interfaces, fixtures and stage components concurrently. Do not pull tasks forward from a future package or invent unapproved product tracks or patch families.
4. If the owner's request is not covered by an approved plan, add a clearly scoped proposal to the roadmap and proceed with independent approved work; ask the owner only when scope, authority or an irreversible decision genuinely requires it. Do not use an unanswered clarification as a reason to leave unrelated work idle.
5. Audit findings are project tasks. The *Approved audit backlog* in the roadmap lists each finding and its owner patch; close the matching entries in `docs/AUDIT.md` (`Status: closed in <version>, <patch or phase>`). A new audit goes at the top of `docs/AUDIT.md` and its IDs are appended to the backlog in the same change. Documentation-only maintenance is not a product patch: it gets an audit entry but no patch letter.
6. When you finish an increment, update in the same change: the roadmap *Status at a glance*, the checklist of the patch or stage phase, the version index, the debt register, `docs/ARCHITECTURE.md` (*planned* to *implemented*), `docs/CAPABILITIES.md`, `docs/MCP.md` when tools change, and `CHANGELOG.md`. Tick a checklist item only when code and a passing check exist, and record the Actions run ID.
7. One source of truth: status lives in `docs/ROADMAP.md`. Do not repeat a different status in README, CAPABILITIES, ARCHITECTURE or stage documents; stage documents hold plans, task checklists and phase journals, and link back to the roadmap for status.

Status vocabulary, used everywhere: **done**, **in progress**, **not started**, **open**, **partial**, **pending verification**. Never invent another label.

## 2. Development and delivery model — package execution is mandatory

Development of R&A is delivered in **packages**. The root [`NEXT.md`](NEXT.md) is the authoritative queue and defines the ordered package queue. The assistant must read it before starting work and take the next incomplete package; it must not invent a different sequence or skip open tasks.

### 2.1 Package protocol

1. Read `NEXT.md`, `docs/ROADMAP.md`, the relevant GROUND/TRACE specifications and roadmaps, this file, and the current code/tests.
2. A package is a complete set of product-code changes, regression tests, verification iterations, documentation, version metadata and CI evidence. Package tasks are not separate assistant sessions or isolated serial tickets.
3. Within the active package, execute **all planned product-code changes in parallel where dependencies permit**, and run the maximum feasible number of independent verification iterations in parallel. Add tests and fixtures alongside each implementation.
4. Continue selecting the next unblocked task from the same package while checks run. A pending or failing check does not justify stopping unrelated safe work in that package.
5. Do not declare a package complete, hand off, or end the work while any executable task, feasible verification iteration, required documentation update or exact-SHA CI check in that package remains incomplete.
6. A package is complete only when every task is completed with evidence, all feasible verification iterations have been run, and required CI is green on the exact final `main` SHA. If an external owner decision/manual action is missing, keep the package `blocked external` and not complete; continue all other executable work. When no further authorized work can progress without that owner action, provide a precise handoff naming the missing action and evidence. Never infer or fabricate owner acceptance.
7. After package closure, update its status and evidence in `NEXT.md`, then take the next package. The assistant does not wait for a new prompt between packages while work remains authorized and executable.
8. New work discovered during execution is appended to the end of `NEXT.md` with a stable ID, package assignment, dependency, test/evidence contract and safety gate. Do not silently delete or reorder existing tasks.

### 2.2 Mainline and branches

- Product work is committed directly to `main` in small, atomic, forward-only commits. Do not create feature branches or pull requests.
- Branches are permitted **only** for isolated tests, experiments, disposable fixtures or reproductions that must not affect product delivery. Such branches are not the delivery source of truth and are not merged as a substitute for direct `main` work.
- Never force-push, rewrite history, or overwrite a concurrent commit. Before each write, verify the current `main` SHA and use a compare-and-swap/expected-SHA update where available.
- Keep `main` buildable. Incomplete or unverified behavior remains disabled, isolated, proposal-only or in shadow mode. A red check blocks activation and changes to its failing surface, not unrelated work in the active package.
- Never weaken, skip or delete checks to make a run pass. Fix product defects or correct demonstrably stale tests without weakening their safety contract.

### 2.3 Package delivery and reporting

- Every code, test, data and documentation change is recorded in `CHANGELOG.md`; delivered increments update every version carrier required by section 4 in the same package increment.
- Maintain `NEXT.md` as the live execution ledger: package status, completed task IDs, remaining tasks, verification iterations, CI run IDs and exact accepted SHA.
- Record the result of each independent iteration, including scenario ID, run ID, exact source SHA, evidence IDs/digest, Critic and integrity result where applicable. Duplicate workflow runs do not count as distinct scenarios.
- Report exact commit SHAs, Actions run IDs and conclusions, remaining tasks/iterations, external blockers, isolated components and evidence required for activation. Never claim a green result that was not observed.
- State commits written by Aether workflows (memory, graph and state files) are not product changes and need no changelog entry or version bump.
- Commit messages are English, imperative, and mention the version when it is bumped. **The subject prefix `evo(reverse):` is reserved** for commits made by Aether's autonomous evolution; never use it yourself.

### 2.4 Critical execution protocol — atomic package completion

Execute the active package in one uninterrupted work sequence. At the beginning, enumerate every task in that package. For each task, implement, verify, and immediately continue to the next independent task. Never stop merely to report partial progress or ask whether to continue. Do not end while any task remains unprocessed. If a task is genuinely blocked, exhaust independent approaches, mark only that task `[!] BLOCKED`, record the concrete reason and exact owner action (if any), and continue every other independent task. Run all applicable tests, linters, and exact-SHA workflows before package closure. A package may be reported only when every task is `[x]` complete or `[!]` blocked and `TASKS_UNPROCESSED: 0`. End the package report with:

`[PACKAGE_STATUS: PROCESSED | DONE: X | BLOCKED: Y | TASKS_UNPROCESSED: 0]`

This protocol does not permit fabricated evidence, bypassing safety gates, or treating an external blocker as completed. Keep working on all authorized, unblocked tasks; an actual platform/context/tool limit must be recorded in the durable execution checkpoint.

## 3. Owner environment

The owner works from GitHub's website on an Android tablet and has no local terminal, Node or npm.

1. Never tell the owner to run `npm`, `pytest`, lint or any shell command as an acceptance step.
2. Every check that matters is encoded in tests and workflows already in the tree. If a patch needs a check to be safe, add or extend an automated test or workflow in the same change.
3. Report status with run IDs and the `AI-DEBUG-SUMMARY.md` evidence. If you have a sandbox, run the checks before committing and say what you ran. That is a courtesy to `main`, not a task for the owner.
4. Secrets and variables are configured by the owner in GitHub; assistants cannot create them. Names only appear in docs, never values (see section 8).

## 4. Version number

The product uses decimal release numbering: public versions advance only as `4.0`, `4.1`, `4.2`, and so on. In npm/JSON carriers, represent each decimal release as a valid three-part SemVer value (`4.0.0`, `4.1.0`, `4.2.0`); never increment a third patch digit. Owner rule (2026-12-11, quoted): "подними в обоих репо версию до 4.1 и в дальнейшем при каждом изменении документации или продуктового кода поднимай версию на одну десятую." Therefore every change to documentation or product code that lands on `main` of this repository and of Evolution_Lab bumps the decimal minor by one step (4.1 → 4.2 → …) in all carriers below, in the same change; this replaces the earlier rule that the version tracks only approved decimal releases. State-only commits written by workflows do not bump the version.

- Every decimal release that lands on `main` updates **all** of these in the same change: `package.json`, `package-lock.json` (root entries), `src/core-version.ts` (`VERSION`), `server.json` (`version` and nested package fields), `docs/ROADMAP.md` (`State as of **X.Y.Z**` and the status table) and any hardcoded version assertion or `State as of` regex in `tests/capabilities-suite.ts`.
- Increment only the decimal MINOR component for the next release (`4.0.0` → `4.1.0`); keep the SemVer patch component at `.0`. When a stage phase closes, align to its target only if it follows the decimal release sequence; never move backwards.
- Do not leave a stale prerelease label after later steps shipped.
- The capability check *Package / one version everywhere* and the Roadmap consistency check must stay green. The consistency check reads the version from `package.json`; never hardcode a third digit in the suite.
- When a product patch closes, its row in the status table says **done** with the release, never *in progress*.

## 5. Repository layout

```
src/            Reverse TypeScript product (ESM, compiled by tsc to dist/)
tests/          Reverse tests, capability suite, quality gates; tests/aether/ and tests/reverse/ hold Python tests
aether/         Aether Python subsystem (core, llm, storage, comms, bridge, skills, config, state, memory)
aether-api/     Cloudflare Worker: authenticated owner chat API and static assets
aether-ui/      Owner Console PWA (static)
scripts/        Operational scripts (for example the evolution rollback script)
docs/           Documentation
.github/workflows/  CI, Aether runtime and deployment workflows
```

- **Nested directories are allowed** anywhere (`src/`, `tests/`, `aether/`, test corpora). The earlier flat-`src/` rule is withdrawn.
- Nested source and test paths are supported by the G0 tooling work. Keep TypeScript, Biome, Knip, size, format, structure, repo-inspector and Critic matching recursive; preserve segment-aware `**` semantics and do not reintroduce flat-only globs or depth restrictions. The rollback script must read `security.allowed_evolution_paths` and `max_changed_files` from `aether/config/settings.yaml` through `scripts/aether-evolution-path-policy.sh`; update the shared parity corpus whenever that policy changes.
- New top-level folders need the owner's approval unless a stage specification names them.
- Source files under `src/` are named `<area>-<name>.ts` and imported as `./area-name.js`; nested folders, once enabled, keep the same naming inside the folder.
- Run `node tests/check-structure.mjs` (and `--built` after a build). It checks Markdown links, the TypeScript import graph and package targets. Every Markdown link you add must resolve, so add linked documents in the same change.
- Language: code, comments, commit messages and all project documentation are English. Translate existing Russian documentation accurately without changing technical meaning, evidence, identifiers, or status. Reply to the user in the user's language.

## 6. Definition of done

A package is finished only when every task and feasible verification iteration in its `NEXT.md` section is complete, the package documentation and changelog are synchronized, and all required CI is green on the exact final `main` SHA. An externally blocked manual/owner action must be explicitly recorded and keeps the package status `blocked external`, never `done`. A change is finished only when everything that applies holds and you have actually seen it pass.

**Reverse (TypeScript) changes**

1. `npm ci`, `npm run build`, `npm test` pass.
2. `npm run verify` (build, `docs:mcp:check`, `quality:static`, tests and the capability suite) shows **no ❌ and no ⚠️ in the area you touched**. For every limitation (🚧) your change removes, rewrite the check so it asserts the new behaviour and shows ✅. New capabilities get new checks, and a check must be able to fail: show it fails against the old code or a deliberate mutation.
3. `node tests/check-structure.mjs --built`, `npm run format:check`, `npm run size:check` and `npm run lint` pass.
4. MCP and CLI stay backward compatible. Tools listed in `docs/MCP.md` match `tools/list` exactly (the table is generated by `npm run docs:mcp:write`; the current count is stated there).
5. Documentation, help text, version metadata and changelog are updated in the same change.
6. The `Capabilities` workflow is green. A push runs one Linux job (Node 22); the full matrix (Linux, macOS, Windows, Node 22 and 24, plus the package check) starts by hand (Actions → Capabilities → Run workflow, `os: all`). Before declaring a patch done, run it. Never claim macOS or Windows results you did not see.

**Aether (Python) changes**

1. `pytest -q tests/aether tests/reverse` passes, and the `Aether CI` workflow is green on the exact commit (it also builds and smoke-tests the Docker sandbox).
2. New behaviour has tests that fail without the change. Tests run offline: no network, no real model calls (the live Gemini smoke test is a separate manual workflow).
3. State migrations are covered by a test that opens data written by the previous version.
4. Any change to the evolution pipeline additionally keeps the rollback parity test green (section 8).

Never weaken, skip or delete a test or check to make a run pass. If a check is wrong, fix the check and explain why. If the product is wrong, fix the product.

## 7. Honesty rules (the most important section)

- Never describe a capability as implemented unless code and a passing check prove it. Planned work stays labelled *planned* in docs, help text, tool descriptions and `limitations` arrays. The GROUND and TRACE documents are plans until their phase journals say otherwise.
- An external engine (Ghidra, Rizin, Frida, GDB, perf, eBPF, ETW, Instruments, Valgrind) is reported as available only when its executable and runtime are actually detected. Never fake output from an absent tool.
- Do not invent measurements, benchmarks, versions, hashes or sources. Every finding carries its source, time, coverage and limitations. Keep the four fact categories apart: measured, statically derived, AI hypothesis, confirmed optimization.
- Analogies, intuition and AI guesses are hypotheses. Never present one as a measured or static fact, never store one as evidence, and never raise a preservation level or a graph confidence because of one.
- Never claim a speedup from one lower mean, a smaller report or less data sent to the model. Improvements need repeated, interleaved measurements, comparable environments and passing validation. A timing improvement is not proof of semantic equivalence.
- When a result is not determined by the available traces, say so (`undetermined`, `partial`, `unavailable`). Do not fill the gap with a plausible guess.
- Legacy product work is for open-source software or software whose developers and rights holders consent. Do not bundle third-party binaries or proprietary code, and do not upload targets or corpus lookups.
- When docs and behaviour disagree, fix whichever is wrong in the same change and add a check so the drift cannot return.

## 8. Safety rules

**Reverse**

- Commands run without a shell (`spawn(command, args)`), always with a timeout, capped output and tree-wide termination. Never build a command line from untrusted strings.
- Reverse is observational by default (`READ_ONLY`). It must not patch binaries, inject into processes or kill arbitrary processes. Anything that changes a target needs the explicit operating mode and permission planned in the roadmap, and changes only isolated workspace copies.
- Never upload target binaries or data. No telemetry. No network calls from the core.
- Never write secrets, tokens, private paths or user data into the repository, logs, tests or evidence. Tests use temporary directories and `REVERSE_HOME`, and clean up every child process.
- Do not commit private binaries or benchmark data. Do not run destructive commands (`rm -rf` outside your own temporary directories, `git reset --hard`, force-push) without the owner's explicit request.

**Aether**

- **Protected ring.** Aether must never modify, and its evolution may never touch: `aether/core/`, `aether/llm/`, `aether/storage/`, `aether/comms/`, `aether/config/`, `aether/state/`, `aether/memory/`, `.github/workflows/`, `tests/aether/` (the authoritative list is `security.protected_paths` in `aether/config/settings.yaml`). Prefixes protect all nested subfolders. You, as an assistant, may edit these files as part of a documented task, but never to make an evolution candidate pass and never to loosen a safeguard (Critic threshold, allowlist, protected paths, sandbox limits, remote gates, rollback) without the owner's explicit instruction in the current conversation. Quote that instruction in the changelog entry.
- **Evolution stays off.** `evolution_enabled` is `false`. Do not set it to `true`, raise an autonomy level, widen `allowed_evolution_paths` or raise `max_changed_files` unless the stage roadmap's launch or promotion criteria are met **and** the owner explicitly instructs it. Record run IDs and the instruction.
- **Rollback parity.** The evolution allowlist exists in three places that must always agree: `security.allowed_evolution_paths` in `aether/config/settings.yaml`, the `case` patterns in `scripts/aether-rollback-evolution.sh`, and the Critic's matcher. The script also requires exactly one changed file. Anything the pipeline may apply must be revertible by the script. Change all of them in one commit together with the parity test.
- **Untrusted data.** Output of Reverse, web pages, issue comments and anything derived from analysed files is untrusted: it goes into model prompts only inside an explicit untrusted-data block, and only structured numeric or enumerated fields drive decisions.
- **Secrets and variables.** Repository secrets and variables are configured by the owner (for example `GEMINI_API_KEY`, `APP_CLIENT_ID`, `APP_CLIENT_SECRET`, `SESSION_ENCRYPTION_KEY`, `AETHER_API_WEBHOOK_SECRET`, `CLOUDFLARE_*`; variables such as `AETHER_CHAT_URL`, `MODEL_CASCADE_LIGHT`, `MODEL_CASCADE_STRONG`). Never print, log, commit or echo values. Workflows keep minimal `permissions`.
- **State files** under `aether/state/` and `aether/memory/` are written by workflows. Do not hand-edit them except for a migration a roadmap task specifies.
- **Public repository.** Issues and comments are public. Do not route confidential data through the legacy Issues channel.

## 9. Engineering rules

**TypeScript (Reverse)**

- `strict`, ESM, Node 22 or newer, **zero runtime dependencies**. A new dependency needs a written justification and the owner's approval; devDependencies are acceptable for build or tests.
- Own code stays compact (about 20 thousand lines today; the ceiling is 50 thousand). Do not reimplement specialist tools (disassembler, debugger, instrumentation); wrap them behind an `AnalyzerProvider`. Never remove evidence, validation or safety code just to save lines.
- Size gate (`tests/size-gate.mjs`): each `src/` file at most **1000 lines**, all `src/` at most **50 000**, every source or test line at most **140 characters**. Raise limits only with an explicit roadmap decision.
- Every operation returns the `Result` envelope from `src/core-types.ts` with honest `status`, `coverage`, `limitations` and `errors`. Return `partial` instead of throwing for bad input or an absent process; throw only for programmer errors.
- Cross-platform from the start (Linux, macOS, Windows). Use `path`, never hard-coded separators. Do not add platform-only code without a branch for the others or a recorded limitation.
- Keep functions small and readable; avoid clever one-liners. Do not write tests that depend on timing luck; prefer deterministic fixtures, generous timeouts and polling with a deadline.

**Python (Aether)**

- Python 3.12; runtime dependencies are pinned in `aether/requirements.txt` and fully resolved in `aether/requirements.lock`. Test/lint tools are isolated in `aether/requirements-dev.txt`. A new Python dependency needs written justification and the owner's approval.
- Deterministic by default: scheduling, scoring, confidence and planning do not call a model. Model calls are bounded per pulse (`max_api_calls_per_pulse`, `max_tokens_per_pulse`) and recorded.
- Fail closed: an unparsed, truncated or schema-violating Reverse output is not evidence. Return structured errors; never let an exception escape into the cognitive loop.
- Use Pydantic models at storage and bridge boundaries; keep time handling in UTC ISO-8601.
- Keep Aether isolated from the Reverse runtime: it talks to Reverse only through the CLI bridge.

## 10. Recurring CI failure modes (do not reintroduce)

These failed on real runs. Fix the product or the check; never weaken gates.

**Formatting and line length.** After any edit to `.ts` under `src/` or `tests/`, run the TypeScript **5.9.x printer** used by `tests/format-check.mjs` so the file matches `printer.printFile` exactly (including the newline format). Hand-merged files cause `TypeScript formatting drift`. Keep every line at most 140 characters after printing: split long unions into intermediate aliases (the printer re-collapses a single long union). Do not put control characters in regex literals (biome `noControlCharactersInRegex`).

**Version single source.** Bump all version carriers together (section 4). Suite hardcodes left on an old digit fail the Roadmap consistency check even when the product is fine.

**MCP tool docs uniqueness.** Capability docs checks reject repeated full sentences in `docs/MCP.md`; rephrase shared constraints per row and keep `tools/list` descriptions in `src/mcp-tools-*.ts` aligned. After editing the tool switch in `mcp-server.ts`, verify every `case` is inside the `switch`.

**Mac / Mach-O / HFS detectors.** `LegacyMacFinding` exposes evidence through `structuralDetectors[].evidence` and the Target Profile; there is no public `formatEvidence` array. Read the first four bytes big-endian: `MH_CIGAM`/`MH_CIGAM_64` means a little-endian object, `MH_MAGIC`/`MH_MAGIC_64` big-endian, and flags and load commands follow that endianness. HFS/HFS+ signature checks need only 1024 + 2 bytes (`BD` / `H+` / `HX` at offset 1024). Keep crafted fixtures consistent with these rules and run `node --test dist-tests/legacy-mac*.js` when Mac detectors change.

**Evolution sandbox limits.** Every test under `tests/` (TypeScript and Python) and the capability suite also run inside the evolution sandbox (`aether/core/evolution.py`): no network, read-only root, `/tmp` mounted `noexec` (512 MiB), `ulimit -n 1024`, 128 processes, 2 GiB memory, 300 s for all steps, and only a compact result line is kept. Tests must not execute files they create in temporary directories and must not open more than a few hundred files at once (write fixtures in bounded batches). Reproduce locally with a `noexec` `TMPDIR` and `ulimit -n 1024` before relying on a new fixture.

**Local loop before commit** (assistants with a sandbox): `npm ci`, `npm run build`, `npm test`, `node tests/format-check.mjs` and the capability area you touched; for Aether, run `bash scripts/preflight.sh` (format, structure, compile, Ruff, pytest and size) and `pytest -q tests/aether tests/reverse` when making an additional focused check. If `npm ci` cannot complete, at least run the TypeScript printer over every changed file. After a failed corrective attempt, diagnose it before changing code; if the correction is wrong, revert that correction with a normal fast-forward commit to the last verified state, then apply the smallest evidence-based fix. Never reset or force-push shared history. Do not claim a green matrix you did not see.

## 11. Stage work: GROUND and TRACE

Both stages are Aether work that happens on `main` under the delivery model of section 2. Their plans live in:

| Stage | Purpose | Specification | Roadmap |
|---|---|---|---|
| **GROUND** (phases G0–G7) | Real measurements through Reverse, a ledger of observations and a knowledge graph built from verifiable evidence | `docs/AETHER_GROUNDING_SPEC.md` | `docs/AETHER_GROUNDING_ROADMAP.md` |
| **TRACE** (phases T0–T8) | Calibrated retrodiction of Aether's own history, an evolution safety envelope, the controlled launch of autonomous evolution and its staged widening | `docs/AETHER_TRACE_SPEC.md` (concept: `docs/TRACE.md`) | `docs/AETHER_TRACE_ROADMAP.md` |

Approved cross-stage design: `docs/AETHER_MOTIVATION.md` defines functional self-motivation and Research Goals within GROUND G5–G7 and TRACE T0–T8. It is not a new parallel track, does not change phase order, and does not authorize runtime activation or evolution.

Rules:

1. **Phases are ordered.** Do not start a phase before its dependencies are **done**, and do not skip a phase. Task IDs (`G1-04`, `T2-03`) and requirement IDs (`GR-xx`, `TR-xx`) appear in commits' changelog entries so work can be traced.
2. **Shadow before active.** New mechanisms start disabled or in shadow mode with safe defaults. A switch to active is its own commit, made only when the documented numeric criteria are met, and is recorded in the phase journal with run IDs. A missing configuration section must leave behaviour unchanged.
3. **Evidence discipline.** A checklist item is ticked only with code, an automated check and a recorded run ID. A refuted hypothesis is a valid result: record it and apply the documented fallback instead of adjusting the test.
4. **Phase checklist.** Each phase closes with the checklist in its roadmap (tests, green workflows, version sync, documentation, rollback plan, recorded limitations).
5. **The evolution launch is the owner's decision.** The launch gate in the TRACE roadmap is evaluated by a script and reported to the owner; setting `evolution_enabled: true` requires the owner's explicit instruction. After launch, the autonomy ladder governs what Aether may change, and any incident demotes the level automatically.
6. **Stage status** is mirrored in one place only: the *Aether stages* part of `docs/ROADMAP.md`. Phase journals in the stage roadmaps hold details.

## 12. Naming

The product is **Reverse**: CLI command `reverse`, npm package `reverse-compact`, environment variables `REVERSE_*`, local store `~/.reverse`, MCP server name `reverse`. The cognitive subsystem is **Aether** (Python package `aether`, state under `aether/`). Stage names are **GROUND** and **TRACE**; their identifiers are `G0–G7`, `T0–T8`, `GR-xx`, `TR-xx`. The R&A 3.0 label is a strategic/documentation baseline, not product semver; see `docs/AETHER_MOTIVATION.md`. Finding IDs `R-xx`, `F-xx`, `N-xx` belong to audits and are unrelated to stage IDs. Provenance labels in Aether code are `ANCHORED`, `DERIVED`, `SIMULATED` and `COUNTERFACTUAL`; they are a different axis from the evidence classes `E0–E4` and must not be confused with them.

## 13. Working with the user

- Answer in the user's language. Keep repository files in English, except the Russian stage documents (section 5).
- Say what you are about to do in one sentence, do it, then report briefly: what changed, how it was verified (run IDs), what was not verified, and the next natural step. Do not narrate every step.
- Report format (owner rule, 2026-12-12): reports to the owner are extremely short and concrete: a few sentences on the work done, very short next steps, owner actions only when needed. If every task of the stage was completed without remarks, write only that all planned work is done, with no explanation. Details belong in the repo documents, not in the reply.
- Ask a question only when the answer changes what you build and cannot be decided from the roadmap, the code or sensible defaults. Otherwise decide and state the decision.
- If you find a defect outside the current task, neither fix it silently nor hide it: report it and propose where it belongs in the roadmap.
- Owner decisions listed in the stage specifications (marked `D-n`) are the owner's to make. Present the options and the default, and proceed on the default only when the specification says it is safe.

## 14. Autonomous execution and no-unnecessary-stops

This policy is mandatory for every AI assistant and every subsequent session working in this repository. It governs execution continuity; it does not expand permissions or override the delivery, security, roadmap, phase-order or owner-approval rules above.

### 14.1. Core requirement

When the owner authorizes a multi-step task, execute the entire authorized scope continuously and autonomously until every requested task and acceptance criterion is objectively verified. The task remains active until then.

Completing an individual step, creating a commit, pushing to `main`, starting CI, receiving an intermediate result or sending a progress update is not completion of the overall task. Do not voluntarily pause, abandon, defer or replace execution with a status-only response while a safe, authorized next action is available.

### 14.2. No unnecessary stops

Do not stop merely because an implementation step is complete, a commit was created, CI is running, a test or workflow failed, a lint/type/build/format check found an error, documentation needs updating, an approach failed once, a progress report could be sent, the response is lengthy or an intermediate milestone was reached. These are normal engineering work. Diagnose, correct, verify and continue the plan.

### 14.3. Mandatory execution loop

For each active task:

1. Read applicable repository instructions, specifications, roadmap and actual Git state.
2. Identify the next incomplete authorized task and its acceptance criteria.
3. Implement that task.
4. Run the narrowest relevant checks, then all required broader checks.
5. Inspect actual results and complete relevant logs.
6. Diagnose failures, apply the smallest safe correction and rerun failed and affected regression checks.
7. Update implementation documentation, the applicable roadmap/checklist and changelog as required by this file.
8. Commit and push using section 2: small atomic fast-forward commits to `main`, guarded by the expected SHA.
9. Verify required workflows for the exact resulting commit SHA.
10. Continue with the next incomplete task until the entire authorized scope is complete.

A successful check for one step does not authorize stopping while other authorized steps remain.

### 14.4. Failure recovery and persistence

A failed test, build, CI workflow or deployment is an engineering problem, not an automatic reason to request owner intervention.

- Retrieve the complete relevant logs and identify the failing command, test, job or dependency.
- Determine whether the cause is implementation, test assumptions, environment, infrastructure or an external service.
- Apply the smallest safe correction; rerun the failed check and affected regression checks.
- Verify results against the exact commit SHA, then resume the original plan.
- Do not repeat an identical failing action without investigating it. For transient infrastructure failures, use reasonable backoff and retry; for deterministic failures, fix the cause.
- If one approach fails, investigate and try another reasonable, safe approach. Do not make unrelated changes merely to turn CI green or weaken security, architecture, compatibility or acceptance criteria.

### 14.5. CI and asynchronous operations

Starting CI, a build, deployment or another asynchronous operation is not completion. Record its run identifier and exact commit SHA, inspect its actual status, wait or poll with available tools, retrieve logs on failure, correct failures and run verification again. Confirm every required workflow passed for the exact final commit. Never infer success from an earlier SHA, another run, a skipped workflow or a still-running operation.

Do not stop merely because an asynchronous operation has not finished. Respect the repository rule that no new work is stacked on a red `main`: fix forward or revert first.

### 14.6. Genuine blockers and owner intervention

A blocker means progress is impossible or unsafe with currently available permissions, information and tools. Examples include inaccessible required repositories/tools, credentials unavailable through an authorized mechanism, an unavailable mandatory external service with no safe alternative, a destructive action requiring approval, an irresolvable material specification conflict, or a security/legal/safety prohibition.

Failing tests, red CI, lint/type/build/format errors, merge conflicts that can safely be resolved, unfamiliar code, missing details discoverable in the repository and documentation work are not blockers by themselves. Before declaring a blocker, investigate and exhaust reasonable safe alternatives.

Request owner intervention only for a genuine remaining blocker. State: (1) the exact blocked task; (2) the precise technical or authorization constraint; (3) evidence; (4) alternatives attempted; (5) why they failed; (6) the minimum specific owner action; and (7) independent tasks that can continue. Do not ask broad questions or ask for information already present. Continue every independent unblocked workstream.

### 14.7. Progress reporting

Progress updates are informational and never terminate execution. Send concise updates at meaningful milestones, such as a significant implementation step, a resolved CI failure, a completed roadmap phase or a genuine blocker. After an update, resume work whenever a safe authorized action remains. Do not declare completion while any required criterion is incomplete, skipped or unverified.

### 14.8. Durable checkpoint and session continuity

Maintain `docs/EXECUTION_STATE.md` as the durable checkpoint for the current multi-step execution. It complements, and never replaces, `docs/ROADMAP.md`, which remains the single source of truth for project and phase status.

The checkpoint records the overall authorized objective, governing roadmap/specification, completed work with verification evidence, current task and status, exact latest commit SHA, relevant Actions run IDs/conclusions, known failures and diagnosis, remaining tasks in execution order, genuine blockers and the precise next action. Update it after each significant milestone and before any unavoidable interruption.

On every new or resumed session:

1. Read this policy and all task-relevant project instructions.
2. Read `docs/EXECUTION_STATE.md`.
3. Inspect the actual Git state and latest commit.
4. Verify evidence for reported tests and workflows; do not trust a checkpoint without checking it.
5. Resume from the first incomplete task without unnecessarily repeating completed work.

If a platform, context, execution or tool limit forces an interruption, preserve the checkpoint and make the next action explicit. A checkpoint is a handoff aid, not proof that its claims are true.

### 14.9. Execution status and completion

Use exactly these execution statuses in `docs/EXECUTION_STATE.md`:

- `IN_PROGRESS` — authorized work remains or required verification is pending.
- `BLOCKED` — a genuine blocker remains after reasonable alternatives have been exhausted.
- `COMPLETE` — every authorized task and acceptance criterion is satisfied and verified, including required checks for the final commit SHA.

Do not use `DONE` as the overall execution status for an individual commit or intermediate task. These execution statuses are separate from the lowercase project/roadmap vocabulary in `docs/ROADMAP.md`; do not replace or conflate the two.

A task is `COMPLETE` only when every in-scope roadmap item is implemented, all acceptance criteria and required tests pass, required CI workflows pass for the final SHA, security/regression checks are satisfied, documentation matches actual behavior, no required step was silently skipped, and remaining limitations/external dependencies are documented. Otherwise keep it `IN_PROGRESS`, or `BLOCKED` only when the blocker definition above is met.

### 14.10. Authorization boundary

This policy does not grant permissions or authorize actions outside the owner's request. Preserve branch protections, expected-SHA fast-forward delivery, secret handling, protected paths, destructive-operation safeguards, phase dependencies and explicit owner decisions. Within those boundaries, prefer autonomous execution over unnecessary confirmation. When the owner authorizes a complete plan, that authorization remains valid for all subsequent steps within that scope until completion or a genuine blocker requiring owner action.

## Quick reference

| Need | Where |
|---|---|
| Project status and next step | `docs/ROADMAP.md` → *Status at a glance* |
| What really works / known limits | `docs/CAPABILITIES.md` |
| MCP tool contract | `docs/MCP.md` (generated table; `npm run docs:mcp:write`) |
| Security model | `docs/SECURITY.md` |
| Aether design, safety, operations | `docs/AETHER_*.md` |
| CI behaviour and diagnostics | `docs/GITHUB.md`, `AI-DEBUG-SUMMARY.md` artifacts |
| Evolution safety settings | `aether/config/settings.yaml` (`security:`) |
| Evolution rollback | `scripts/aether-rollback-evolution.sh`, `.github/workflows/aether_rollback.yml` |

| Workflow | Trigger | Role |
|---|---|---|
| `capabilities.yml` | push to `main`/`develop`; manual `os: all` | Build, tests, capability suite, cross-platform matrix |
| `structure.yml`, `supply-chain.yml` | push; manual | Layout and link checks; dependency and package audit |
| `aether_ci.yml` | push on Aether paths | Python tests, Docker sandbox build and smoke test, dispatch probe |
| `aether_pulse.yml` | scheduled/event trigger; owner issue or comment | Cognitive pulse and owner replies |
| `aether_sleep.yml` | scheduled/manual trigger | Memory consolidation, source indexing, reflection |
| `aether_rollback.yml` | after required workflows complete; manual | Reverts a failed evolution commit |
| `aether_api_deploy.yml`, `aether_pages.yml` | manual; push to `aether-ui/` | Deploy the chat Worker and the Owner Console |
| `aether_gemini_smoke.yml`, `aether_dispatch_probe.yml`, `aether_remote_dispatch_test.yml`, `aether_rollback_guard_test.yml` | manual | Live-model, dispatch and rollback acceptance probes |
| `mutation.yml`, `nightly-full-verification.yml` | manual | Mutation testing; deep cross-platform verification |

## Iteration-based development and assistant reporting

- The project uses Evidence-Based Verification Iterations, not time countdowns, as its development-readiness model.
- Never report an elapsed-time countdown for development, gate closure, scenario-iteration acceptance or readiness. Report the exact remaining tasks and verification iterations instead.
- Every status update and owner-facing readiness report must state: remaining tasks, remaining verification iterations, completed/required iterations for each active gate, missing scenario IDs, and any owner decision still required.
- A Verification Iteration is a uniquely identified, reproducible scenario run bound to a source SHA and evidence digest, reviewed by an independent Critic and integrity-verified. Re-running the same scenario does not increase distinct scenario coverage unless the gate explicitly requires independent repetitions.
- Use logical time for accelerated simulation of timers, expiry and schedules. Mark the time model in evidence. Do not use logical-time simulation to claim real persistence, backup, crash recovery or external-infrastructure durability; those scenarios require real infrastructure evidence, but readiness is still counted by completed scenarios rather than elapsed time.
- Gates close on required scenario coverage, quality thresholds, negative tests, independent review and evidence integrity. A workflow's cron schedule is an execution trigger, never a readiness unit.
- When exact iteration counts are not yet defined for an open workstream, create the scenario/task breakdown before reporting a numeric estimate. Do not invent an iteration count or convert elapsed time into an iteration.
- Preserve `evolution_enabled=false` until every launch gate passes and the owner separately authorizes activation.
