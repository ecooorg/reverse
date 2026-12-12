# Roadmap

Production repository: `ecooorg/Aether_Reverse`. Isolated evolution research and experiment repository: `ecooorg/Evolution_Lab`. Older repository names in historical CI/run links below are retained as provenance for those past runs.

The design behind each item is described in [ARCHITECTURE.md](ARCHITECTURE.md). Rules for assistants are in [AGENTS.md](../AGENTS.md); the reasons behind accepted tasks are in [AUDIT.md](AUDIT.md).

Aether stage references: [GROUND specification](AETHER_GROUNDING_SPEC.md) and [roadmap](AETHER_GROUNDING_ROADMAP.md); [TRACE concept](TRACE.md), [specification](AETHER_TRACE_SPEC.md), [decisions](AETHER_TRACE_DECISIONS.md) and [roadmap](AETHER_TRACE_ROADMAP.md); approved cross-stage [motivation and Research Goals specification](AETHER_MOTIVATION.md).

## How to read this file

This file is the single source of truth for **what is done, what is not done and what to do next**. Read it in this order:

1. [Status at a glance](#status-at-a-glance): the current version, the active patch and the next concrete step.
2. [Delivery plan](#delivery-plan-foundation-al-and-product-patches-mq): the one ordered table of all patches A–Q, how progress is measured and what "done" means.
3. [Active work: product patches M–Q](#active-work-product-patches-mq): the scope and delivery rules, historical M–P checklists (closed) and the [Q plan](#detailed-plans-for-patches-n-o-p-and-q) (partial). New product work is maintenance or scoped Q residual deepening.
4. [Carry-over debt register](#carry-over-debt-register): approved tasks that are still open although their patch is closed or that have no recorded closure, and the [debt closure schedule](#debt-closure-schedule) that fixes when each one must be closed (none may remain open past Q).
5. Reference material, in this order: [completed foundation A–L](#completed-foundation-patches-al) (historical records, do not re-open), [approved audit backlog](#approved-audit-backlog-audit-1-approved-2026-11-09) (every finding and recommendation with its status), [coverage table](#coverage-of-the-roadmap), [release history](#release-history) and the original [core readiness criteria](#core-development-order-and-completion-criteria).

**Status vocabulary** used everywhere in this file: **done** (code, automated check and documentation are in place, and the capability gate was run), **in progress** (some items delivered, acceptance criteria still open), **not started**, **open** (an approved task without delivery), **partial** (delivered in part; the remainder is named), **pending verification** (delivered and tested locally, but a run that only GitHub Actions can provide is not recorded). Checkboxes: `[x]` delivered and proven, `[ ]` not delivered. Nothing is marked done without code and a passing check (AGENTS.md section 5).

**When you finish work, update in the same change:** the [status dashboard](#status-at-a-glance), the checklist of the patch, the [version index](#version-index), the affected backlog rows here and in AUDIT.md, the [debt register](#carry-over-debt-register), `ARCHITECTURE.md` (*planned* to *implemented*), `CAPABILITIES.md` and `MCP.md`.

## Development execution policy — parallel by default

The owner-approved execution model is continuous parallel development. Roadmap order expresses dependencies and readiness, not a rule that implementation must wait for the previous item to finish testing. Assistants must maintain a broad plan across GROUND, TRACE and approved Reverse maintenance; implement independent current- and later-stage components in parallel; and run tests/Actions continuously in the background. Tests decide when a component may be connected to a higher-level runtime, not whether unrelated implementation may proceed. Unverified components remain isolated, disabled, proposal-only or shadowed. A failing check blocks activation of the affected component, while independent work continues. See the mandatory assistant protocol in [AGENTS.md §2](../AGENTS.md).

## Readiness measurement model

AETHER development progress is reported as remaining tasks and evidence-based verification iterations. Scheduled workflow frequency is an execution trigger, never a readiness unit. See [Iteration Readiness](ITERATION_READINESS.md) and the [Product and Verification Iteration Plan](PRODUCT_AND_ITERATION_PLAN.md).

## Status at a glance

State as of **4.63.0** (2026-12-12). Product patches A–P are complete; Q is partial. GROUND G0–G2 are done; G3–G7 are in progress and their acceptance gates are open. TRACE T0–T2 are in progress; T3–T8 are not started. Autonomous source evolution is disabled (`evolution_enabled=false`) and G5 is shadow. T2-04+ residual safety work is decomposed into nine read-only scenarios. Controlled test evolution runs up to 250 attempts (usage: `aether/state/test_evolution_trial.json`). Status, run ids and open work: [NEXT.md](../NEXT.md) (Wave H is the current plan); releases: [CHANGELOG.md](../CHANGELOG.md).


| Area | Status | Next evidence / gate |
|---|---|---|
| What is the product version? | **4.63.0** | CI run ids for each release are in CHANGELOG.md and NEXT.md; a version is verified only when named exact-SHA runs are recorded there |
| Product | A–P done; Q partial | Continue only approved Q residuals and maintenance |
| GROUND G2–G4 | In progress | G3 accelerated 7/7 shadow checks passed (latest run 48490179256); seven signed scenario iterations remain. pinned-runner G4 run 48518198484 passed all eight metric calibrations and same-code controls at unchanged `max_cv=0.10`. Details: NEXT.md. |
| G5-06/07 | Implementation delivered; iteration acceptance open | Exact-SHA sleep acceptance 48490837769 completed G5 evidence and read-only comparisons; owner reference remains null, eight independent shadow scenario iterations still gate activation; mode stays shadow |
| G6/G7 | In progress |
| Owner chat | In progress | Worker serves PWA/config before session auth; composer is private-API-only and has no public Issues fallback; deployment smoke run 48506711446 and Pages redirect run 48505858379 passed. Details: NEXT.md. | G6 trust/coverage card deployed; registered coverage/trust scenarios remain open. G7 exact-SHA sleep acceptance 48490837769 recorded two reproducibility windows and five read-only profiles; G7 retention and recovery scenario iterations remain open |
| TRACE T0 | In progress | T0-05 200-history probe measured (artifact 48351150085); T0-07 full candidate-cycle phase instrumentation/reporting added, but no real end-to-end candidate sample exists: the first 14-attempt tranche ended unavailable due Gemini HTTP 503. Details: NEXT.md. |
| TRACE T1/T2 | In progress, shadow/preparation | T1-11 cycle gate and T2-01/02 immutable Safety Ledger + preregistration foundations implemented. Details: NEXT.md. |
| TRACE T3–T8 | Not started | T4-04 read-only Git-history `/why` adapter delivered as preparation; attribution remains undetermined without registered benchmark observations. Preserve phase launch gates |
| Evolution | Disabled | Keep `evolution_enabled=false`; no launch authorization |
| Audit v2 | Implementation delivered; exact-SHA remote checks passed | Audit 74 records exact-SHA run IDs; macOS full-matrix rerun remains pending |


**Safety invariant:** no protected-path policy, evolution allowlist, Critic threshold or autonomy level was relaxed. G5 stays in shadow until the iteration gate and a verifiable owner-comment permalink are present.

## Delivery plan: foundation A–L and product patches M–Q

This plan closes **every** item listed in the release sections below (0.2, 0.3, 0.4 and Later), so that Reverse can analyze a program, reverse-engineer it, find the cause of excessive resource use, apply an optimization and prove the result, and then diagnose and restore old software. Each patch is a large, independently releasable unit: it ends in a merged, tested change set, not in a partially working branch. The patches are ordered by dependency; the release sections further down describe the same work item by item. Current assistant execution is package-based: see [NEXT.md](../NEXT.md), which divides all remaining approved work into five append-only packages.

### How progress is measured

The capability verification workflow (`.github/workflows/capabilities.yml`, locally `npm run verify`) is the burn-down chart. Today it reports ✅ verified, 🚧 confirmed limitation, ⚠️ drift and ❌ failed for every check on Linux, macOS and Windows. A patch is **done** only when all of the following hold:

1. Every roadmap item it claims is implemented and has an automated test.
2. Every 🚧 check the patch targets is rewritten so it asserts the new behavior and shows ✅ on all three operating systems; new capabilities get new checks.
3. No ⚠️ drift remains for the area it touches, and no ❌ appears anywhere.
4. Existing MCP tools and CLI commands keep working (backward compatible); new tools are listed in [MCP.md](MCP.md) and the tool table matches `tools/list`.
5. [ARCHITECTURE.md](ARCHITECTURE.md) marks the section as implemented instead of planned.
6. Every row of the [approved audit backlog](#approved-audit-backlog-audit-1-approved-2026-11-09) assigned to the patch is closed, and the matching findings in [AUDIT.md](AUDIT.md) say `Status: closed in <version>`.

Version 1.0 is reached when patches A–K are done and the capability matrix contains no 🚧 for an in-scope capability.

### Order and dependencies

One table for every patch. Patches A–L are the completed 1.0 foundation; M–Q are the only future product patches (see [Active work](#active-work-product-patches-mq)).

| Patch | Name | Milestone / release | Depends on | Status |
|---|---|---|---|---|
| A | Defect closure and verification gate | 0.1.x (0.1.1) | none | done |
| B | Process intelligence and safety | 0.2 | A | done |
| C | Measurement engine and baselines | 0.2 | A | done |
| D | Evidence engine, research sessions and MCP surface | 0.2 | B, C | done |
| E | Static analysis core | 0.3 | A | done |
| F | Provider framework, Ghidra and Rizin | 0.3 | E | done |
| G | Dynamic analysis: Frida and GDB | 0.4 | F, B | done |
| H | Native profilers and hotspots | 0.4 | B, F | done |
| I | Validation, integrity and reports | 0.4 | C, D | done |
| J | Controlled optimization loop | 1.0 | G, H, I | done |
| K | Runtime analyzers and on-demand extensions | 1.0 | F, J | done |
| L | Agent integration and distribution | 1.x (core in 1.0.0, hygiene in 1.0.1) | D, J | done (full H-09 harness and optional single-file binary remain open) |
| M | Windows compatibility, DOS through Windows 7-era (up to 2010) | 1.2 | A–L foundation; steps 0–8; reference trials | **done** (1.2.0) |
| N | Old Linux software | 1.3 | M shared contracts and evidence model | **done** (1.3.5) |
| O | Classic Mac and early macOS software | 1.4 | N shared contracts and environment/replay foundations | **done** (1.4.0) |
| P | Legacy Android software | 1.5 | O shared contracts; Android foundations already present in E/J | **done** (closed **1.5.22**) |
| Q | Newer generations and unified compatibility intelligence | 2.0 | M–P complete | **partial** (2.0.5 baseline; approved residuals remain) |

B and C can proceed in parallel after A; E can start at the same time. G and H can proceed in parallel once F is done (historical note; A–L are complete).

**Superseded classification.** Earlier drafts listed N *Execution environments*, O *Behavior capture and replay* and P *Function equivalence lab and migration advisor* as separate patches and M as "Compatibility diagnosis and legacy formats" (1.1–1.5). Audit 18 (F-71) replaced that with the platform sequence above. The three capability areas were not dropped: they are acceptance dimensions 3 to 5 of **every** product patch M–Q (see [Scope and acceptance for every product patch](#scope-and-acceptance-for-every-product-patch)).

## Active work: product patches M–Q

Patches A–L are the completed 1.0 foundation and remain historical release records. All remaining product work is delivered as **five sequential product patches: M, N, O, P and Q**. These letters are the only active planning units. Detailed plans for N, O, P and Q follow the Patch M checklist below. Do not create parallel tracks, platform-wave sub-patches, M1-style release plans, or separate cross-cutting patch families. A patch may have internal implementation tasks, but it is released and accepted as one product outcome.

Each patch is a vertical product slice: detection and Target Profile, compatibility diagnosis, required execution environment, behavior capture/replay, validation/equivalence where an oracle exists, MCP/CLI surface, documentation, and end-to-end reference trials are delivered together to the extent relevant to that target family. Reuse shared interfaces; do not defer a capability to a later patch if it is necessary to make the current platform slice useful. Q consolidates and generalizes the completed platform work rather than introducing a second planning taxonomy.

### Ordered product patches

| Patch | Target and outcome | Target release | Depends on |
|---|---|---:|---|
| M | **Complete Windows compatibility, DOS through Windows 7-era software (up to 2010).** Finish the initial 1.1 Windows detector slice; deliver evidence-backed Target Profiles, sourced API/runtime compatibility diagnosis, relevant execution providers, behavior capture/replay, preservation reporting and migration recommendations. | 1.2 | A–L foundation; initial Windows analyzer in 1.1.0-beta.1/.2 |
| N | **Old Linux software.** Support a.out/early ELF, old libc and ABI generations, legacy desktop/audio stacks and old package formats; deliver the same end-to-end diagnosis, environment, replay and validation workflow. | 1.3 | M shared contracts and evidence model |
| O | **Classic Mac and early macOS software.** Support 68k, PEF/CFM, resource forks, PowerPC and early Intel Mach-O, Carbon and legacy bundle layouts; deliver end-to-end recovery and preservation workflow. | 1.4 | N shared contracts and environment/replay foundations |
| P | **Legacy Android software.** Support Dalvik/early ART, old API levels, 32-bit ARM/x86/MIPS native components and legacy framework behavior; deliver device/emulator diagnosis, capture/replay and preservation validation. | 1.5 | O shared contracts and Android foundations already present in E/J |
| Q | **Newer generations and unified compatibility intelligence.** Extend the proven workflow to post-2010 Windows, newer Linux, modern/classic-transition macOS and newer Android generations; unify profiles, API/runtime knowledge, evidence, confidence, environment matrices and migration reports across all supported platforms. | 2.0 | M–P complete |

### Scope and acceptance for every product patch

Every patch must deliver all of the following for its target family, with honest limitations where a platform or external engine cannot provide a capability:

1. **Target Profile and static inventory:** executable/container formats, architecture, ABI, OS era, toolchain/runtime/framework, installer/packager and dependencies. Every field links to source evidence, confidence and coverage.
2. **Compatibility diagnosis:** sourced, versioned OS/API/runtime availability data; concrete findings for missing/changed APIs, libraries, permissions, filesystem/registry/preferences, locale, graphics/audio, timing and hardware assumptions. Hypotheses remain separate from facts.
3. **Execution and observation:** real provider detection, user-supplied licensed images, environment fingerprints, bounded execution, first-failure diagnostics and traces. No fabricated provider results.
4. **Behavior capture and replay:** deterministic scenarios for applicable inputs, outputs, files, UI and other observable side effects; nondeterminism controls and explicit replay limitations.
5. **Preservation and migration:** differential validation against an oracle, coverage and residual-risk reporting, L0–L3 preservation levels, and ranked migration options. Without an oracle, preservation remains L0.
6. **Product integration:** stable CLI/MCP contracts, matching `docs/MCP.md`, capability checks, security review, examples and updated README/architecture/capabilities docs.
7. **Reference trials:** at least two reproducible reference-program scenarios where lawful fixtures and environments exist: diagnose/restore a program that fails in the current environment, and compare a changed/repackaged/reimplemented version against the original. If a platform oracle or licensed environment is unavailable, record that as an explicit release limitation rather than claiming success.

### Delivery rules

- Work strictly in M → N → O → P → Q order. Do not start a later patch while the current patch's acceptance criteria remain open, except for a documented blocking fix.
- Internal work breakdowns are not patch names and must not appear as competing roadmap classifications.
- Each patch has one scope, one acceptance checklist, one release record and one capability-gate result. A documentation-only maintenance change does not count as a product patch and is not folded into these five deliverables.
- Preserve backward compatibility and all existing safety gates. Legacy analysis is limited to open-source software or software with full rights-holder consent; operating-system images and proprietary tools are user supplied, never bundled.
- The initial Windows slice in 1.1.0-beta.1 and detector increment in 1.1.8 are historical progress within M, not separate future roadmap units. Patch M is closed at 1.2.0; residual G/H scope that spans platforms continues in O–Q.

**Version policy:** M 1.2, N 1.3, O 1.4, P 1.5, Q 2.0. Do not assign versions to internal tasks or invent intermediate patch labels. Patch L remains part of the completed 1.0 foundation, not a parallel future track.

### Patch M working checklist

Patch M (Windows compatibility through 2010) is done and closed at 1.2.0. The step-by-step checklist is in `archive/docs/ROADMAP_arch.md`; open follow-ups are tracked in the debt register and NEXT.md.

### Detailed plans for patches N, O, P and Q

The plans are closed; see the closure record below and `archive/docs/ROADMAP_arch.md`.

### Closed patch records (N, O, P, Q and their maintenance releases)

The step-by-step working plans and per-release repair notes of Patches N, O, P and Q (releases 1.3.x to 2.0.8) were removed in 4.19; they are in git history (`git log -p -- docs/ROADMAP.md`). Closure facts that remain binding:

- **Patch N** (old Linux software) is **done**, closed at 1.3.5.
- **Patch O** (Classic Mac and early macOS software) is done, closed at **1.4.0** (1.4.0 — Patch O closed).
- **Patch P** (legacy Android software): done, closed at **1.5.22**.
- **Patch Q** (newer generations and unified compatibility intelligence): closed at **2.0.0** for the original scope; Q is **partial** because approved residuals remain (see NEXT.md).

## Carry-over debt register

Approved tasks that are **not** closed, collected from the backlog, the patch records and the audits, so that nothing hides inside a patch marked done. None of them is recorded as blocking Patch M. "State" says what was verified at 1.1.8; "No implementation found" means a search of `src/` for the feature found nothing. Every assignment below was approved by the maintainer on 2026-11-11 and is part of the plan. The task itself lives as a checkbox inside the plan of the patch that owns it (Patch M checklist section 8; section 8 of the N, O, P and Q plans), so a patch can be worked from its own description alone; this register and the debt closure schedule are indexes.

### Approved tasks without delivery or without recorded closure

| ID | Task | Backlog assignment | State at 2.0.8 (debt rows below include signed residual after Q partial) | Handling |
|---|---|---|---|---|
| F-75 / R-03 | Pin the two remaining tag references in `.github/workflows/supply-chain.yml` to full commit SHAs | 1.0.1 (R-03 recorded closed) | …|
| R-20 | Sandbox for executed targets under `CONTROLLED_EXECUTION` (bwrap/unshare, sandbox-exec, Job Objects/AppContainer or a container provider; …|
| R-14 | Merkle root, Ed25519 detached signature, `reverse export` / `reverse verify` | I (done) | Hash chain and optional HMAC-SHA256 are done; …|
| R-11 | Hardening-flag report (PIE, NX, RELRO, canary, CFG, ASLR) | E (done) | **Partial:** PE DllCharacteristics flags in M step 3; ELF …|
| R-10 | Opt-in providers: lief/goblin, objdump/readelf, capa, yara-x, diec, syft, osv-scanner, cargo-auditable, Go build info | E, F, H (done) | …|
| R-12 | Profile ingestion in standard formats (perf, pprof, `.cpuprofile`, Speedscope, Firefox Profiler); eBPF via bpftrace | H (done) | Export …|
| R-15 | Golden results and the three reference trials as manual CI jobs | J (done) | N/Linux golden manifest and expectations delivered in 1.3.6; …|
| R-01 | Mutation testing (Stryker) on pure modules | D (done) | Stryker baseline recorded in 1.3.10: 47.72 % on four pure modules (floor 45 %) | …|
| R-04 | Fuzz and property tests (`fast-check`) for parsers | D (done) | Partial: deterministic hostile process-parser corpus; `fast-check` …|
| R-05 | Linter, `knip`, `jscpd`, own-line size gate | C (done) | Done in 1.3.10: Biome linter, `jscpd` and `knip` join the format/size gates and …|
| R-07 | Contract-first MCP (docs generated from one definition) | D (done) | **Closed in 1.3.6:** `docs/MCP.md` tool table generated from the …|
| R-19 | Windows/macOS metric parity: persistent helpers instead of a fork per sample; `typeperf`/ETW and `libproc` | D/H (done) | Windows …|
| F-08 | Single-PID fast path for inspection and sampling | B (done) | Linux, Windows and macOS done (`ps -p` on darwin, 1.3.11) | *Closed:* O step …|
| F-06 | MCP protocol: stateless 2026 protocol era | D (done) | Stateful revisions through 2025-11-25 only | *Approved:* Q step 0 (box in the Q …|
| R-08 / R-18 / H-09 | Full live-agent evaluation corpus harness; optional single-file binary | L | Core shipped in 1.0.0; lite evaluation …|
| H-03 / H-04 / H-05 / H-06 / H-07 / H-08 / H-10 | Similarity adapters, deterministic-first rule, authorization enforcement, corpus policy, oracle …|
| G-01…G-10 | Compatibility diagnosis, legacy formats, execution environments, capture/replay, equivalence, migration, legal policy, platform …|

## Completed foundation: patches A–L

Historical records of the 1.0 foundation. These patches are done; do not re-open them. Remaining debts from them are in the [carry-over debt register](#carry-over-debt-register).

### Patch A — Defect closure and verification gate (0.1.x) — done, released as 0.1.1

Goal: make the existing 0.1.0 trustworthy before building on it. Every ⚠️ drift found by the capability suite is fixed, and the suite now asserts the corrected behavior.

(Condensed in 4.22; full section: `archive/docs/ROADMAP_pre_4.22_arch.md`.)

### Patch B — Process intelligence and safety (0.2) — done (closure verified in 0.2.0-beta.8)

**Implementation status: done and verified on Linux, macOS and Windows (A–D closure run of 0.2.0-beta.8).**

(Condensed in 4.22; full section: `archive/docs/ROADMAP_pre_4.22_arch.md`.)

### Patch C — Measurement engine and baselines (0.2) — done (core in 0.2.0-beta.6; Windows and quality residual gates closed in 0.2.0-beta.8)

**Done in 0.2.0-beta.3:** command-execution gate, allowlisted child environment and tool annotations (F-01); statistics, warm-up runs, failed-run exclusion and the `improved`/`regressed`/`no_significant_change`/`insufficient_evidence` verdict (F-04, most of R-13); environment fingerprint, comparability warning and `get_environment_fingerprint`; `noUnusedParameters`, `.gitattributes`, Node 22+ (F-14, R-16).

(Condensed in 4.22; full section: `archive/docs/ROADMAP_pre_4.22_arch.md`.)

### Patch D — Evidence engine, research sessions and MCP surface (0.2) — done (core in 0.2.0-beta.6; A–D closure verified in 0.2.0-beta.8)

Closes **Advanced Evidence Engine**, the remaining MCP tools of 0.2 and the **0.2 acceptance criteria**.

(Condensed in 4.22; full section: `archive/docs/ROADMAP_pre_4.22_arch.md`.)

### A–D closure evidence (CI run of 2026-11-10)

Source: the A–D closure workflow (run 42775483864, commit `996cbf4`, 0.2.0-beta.8) and its real-cgroup job; Structure and Capabilities workflows green on the same tree. Linux and macOS cells: 110 ✅, 9 🚧, 0 ⚠️, 0 ❌. Windows cells: 109 ✅, 10 🚧, 0 ⚠️, 0 ❌. Real-cgroup job: ✅. Anything not listed as ✅ here is not claimed.

(Condensed in 4.22; full section: `archive/docs/ROADMAP_pre_4.22_arch.md`.)

### Patch E — Static analysis core (0.3) — done, released as 0.3.0-beta.1

Closes the first half of the 0.3 section: structural binary analysis and dependency analysis.

(Full text: archive/docs/ROADMAP_arch.md.)

### Patch F — Provider framework, Ghidra and Rizin (0.3) — done, released as 0.3.0-beta.2

Closes the second half of the 0.3 section and the **Plugin loading and provider lifecycle** item.

(Full text: archive/docs/ROADMAP_arch.md.)

### Patch G — Dynamic analysis: Frida and GDB (0.4) — done, released as 0.4.0-beta.1

Closes the dynamic-analysis part of the 0.4 section.

(Full text: archive/docs/ROADMAP_arch.md.)

### Patch H — Native profilers and hotspots (0.4) — done, released as 0.4.0-beta.1

Closes **Function hotspots via real external profilers** and the **Disk/network I/O providers** items.

(Full text: archive/docs/ROADMAP_arch.md.)

### Patch I — Validation, integrity and reports (0.4) — done, released as 0.4.0

Closes the validation, integrity and reporting part of the 0.4 section.

(Full text: archive/docs/ROADMAP_arch.md.)

### Patch J — Controlled optimization loop (1.0) — done in 0.5.0-beta.2

Closes the research cycle (investigation, diagnosis, hypotheses, experiment, verification, decision, report) described in [ARCHITECTURE.md](ARCHITECTURE.md). The orchestration stays with the AI agent; Reverse provides the deterministic steps and enforces the safety rules.

(Full text: archive/docs/ROADMAP_arch.md.)

### Patch K — Runtime analyzers and on-demand extensions (1.0) — done in 1.0.0-beta.1

Closes the remaining **Later** items.

(Full text: archive/docs/ROADMAP_arch.md.)

### Patch L — Agent integration and distribution (1.x) — core in 1.0.0, hygiene in 1.0.1

Closes audit tasks R-08 and R-18 (core) and quality debts R-03 / F-16 / R-05 (partial).

(Full text: archive/docs/ROADMAP_arch.md.)

### After 1.0.1 — planned order

1. Optional knip/jscpd and R-19 platform helpers when they block real work.

(Full text: archive/docs/ROADMAP_arch.md.)

## Coverage of the roadmap

| Roadmap section | Closed by |
|---|---|
| 0.2 Advanced Process Inspector | B |
| 0.2 Time-Series Performance Profiler | B |
| 0.2 Process Safety & Resource Control | B |
| 0.2 Advanced Benchmark Engine | C |
| 0.2 Advanced Evidence Engine | D |
| 0.2 MCP interface | D (tools for process data in B and benchmarks in C) |
| 0.2 acceptance criteria | D |
| 0.3 static analysis, dependency analysis | E |
| 0.3 provider contracts, Ghidra, Rizin | F |
| 0.4 Frida and GDB | G |
| 0.4 test-suite adapters, fixtures, equivalence reporting, integrity, reports | I |
| Later: function hotspots, disk/network I/O | H |
| Later: JS/Electron, .NET, WASM, plugin loading, HTTP MCP, extensions | F (plugin loading), K (the rest) |
| Core readiness criteria and the two trial scenarios | J |
| Hypothesis ledger, similarity providers, authorization, oracles (Audit 3) | D, F, L, M–Q (see the Audit 3 table) |
| Legacy compatibility and recovery product outcomes | M–Q in strict sequence (see Product delivery after 1.0) |

## Approved audit backlog (Audit 1, approved 2026-11-09)

Every finding (F-xx) and recommendation (R-xx) of [Audit 1](AUDIT.md) is an **approved project task**. Each belongs to exactly one patch (or is already closed). A patch is not done until its rows here are closed and the matching findings in [AUDIT.md](AUDIT.md) carry `Status: closed in <version>`. The capability suite checks that every ID of the audit appears in this table. New audits append their IDs here in the same way. In rows and audits written before the consolidation, the label **M1** is a historical name for the early increments of Patch M (1.1.0-beta.1 and .2); it is not a separate patch.

### Findings (Audit 1, approved 2026-11-09, plus the later findings F-50 to F-88; sorted by ID — F-18 to F-41 follow in the tables of Audits 4 to 6)

| ID | Task | Patch / status |
|---|---|---|
| F-01 | Command-execution gate: command-running MCP tools refuse unless the operator selects …|
| F-02 | Correct median for even counts | closed in 0.2.0-beta.2 |
| F-03 | Output cap counted in bytes | closed in 0.2.0-beta.2 |
| F-04 | No `improved`/significance claim from means; exclude failed runs; minimum runs and confidence interval, …|
| F-05 | Validation never matches truncated output | closed in 0.2.0-beta.2; normalization rules in **I** |
| F-06 | (a)–(c) protocol errors | closed in 0.2.0-beta.2; stateful revisions through 2025-11-25, titles, output …|
| F-07 | Page size and `CLK_TCK` read from the OS; one documented CPU-percent convention | closed in 0.2.0-beta.6 |
| F-08 | Single-PID fast path for inspection and sampling; cached `btime`, page size, tick rate | **closed in …|
| F-09 | File and size caps, `lstat`, `.wasm`; comment-aware imports | closed in 0.2.0-beta.2 (caps); …|
| F-10 | Dependency groups kept per group, `peerDependencies`, lockfiles | closed in **0.3.0-beta.1 / E** |
| F-11 | Streamed hashing, atomic evidence writes, lookup by evidence id, one evidence code path | closed in …|
| F-12 | Process-group kill with identity-checked sweep; real counts on Windows | closed in 0.2.0-beta.6 |
| F-13 | Mach-O CPU type and fat slice table, PE `e_lfanew` beyond the buffer reported as `partial` | closed in …|
| F-14 | Remaining: `.gitattributes`, `noUnusedParameters` | closed in 0.2.0-beta.3 |
| F-15 | Documentation drift and the planned-tools check | closed in 0.2.0-beta.2 |
| F-16 | Split capability harness | closed in **1.0.1** (entry + `capabilities-suite.ts`) |
| F-17 | Threat model: agent as untrusted caller, prompt injection through target data | closed in 0.2.0-beta.5 |
| R-25 | Docs lagged E–I implementation | closed in **0.4.1** |
| F-50 | CLI android help text wrong | closed in **0.4.1** |
| F-51 | Ghidra import-only without postScript | closed in **0.4.1** |
| F-52 | Frida/GDB trivial probes only | closed in **0.4.1** |
| F-53 | No isolated change workspace before J | closed in **0.5.0-beta.1 / J** |
| F-54 | No deterministic optimization decision helper | closed in **0.5.0-beta.1 / J** |
| F-55 | No git worktree path for changes | closed in **0.5.0-beta.2 / J** |
| F-56 | No adb install/pm clear/snapshot helpers | closed in **0.5.0-beta.2 / J** |
| F-57 | No E2E reference-shape trials | closed in **0.5.0-beta.2 / J** |
| F-58 | No JS/Electron/.NET/WASM analyzers | closed in **1.0.0-beta.1 / K** |
| F-59 | No optional HTTP MCP with auth | closed in **1.0.0-beta.1 / K** |
| F-60 | No MCP prompts/resources for agents | closed in **1.0.0 / L** |
| F-61 | No reverse setup / skill install | closed in **1.0.0 / L** |
| F-62 | No H-09 prompt evaluation harness | closed in **1.0.1** (lite) |
| F-63 | No deterministic Windows legacy executable header/marker analyzer | initial slice in **1.1.0-beta.1 / …|
| F-64 | No recorded declared authorization basis for legacy analysis | initial gate in **1.1.0-beta.1 / M**; …|
| F-65 | Initial M slice not reflected consistently in package metadata and project documentation | closed in …|
| F-66 | CI AI summary could crash or omit actionable diagnostics | closed in **1.1.0-beta.1 maintenance** |
| F-67 | CI AI summary could misclassify capability-suite test failures as formatting failures | fix in …|
| F-68 | Windows legacy analyzer lacked PE imports and structural framework signatures | closed in **1.1.8 / …|
| F-69 | Legacy compatibility candidates ignored PE import evidence | closed in **1.1.8 / M1** (selected …|
| F-70 | Legacy authorization was not embedded in analysis results | closed in **1.1.8 / M1** |
| F-71 | Future platform and cross-cutting work used overlapping patch classifications | closed in …|
| F-76 | M/N legacy execution, capture/replay, preservation, migration and calibration APIs lacked shared …|
| F-77 | Calibration manifests did not enforce SHA-256/source/license provenance and accepted unexpected …|
| F-78 | M/N G/H status and architecture statements contradicted actual delivered scope | closed in 1.3.7 …|
| F-79 | `ghidra-similarity` returned a zero score when no BSim database was configured, risking a false …|
| F-80 | Ten TypeScript source/test files failed the formatter gate in the 1.3.7 full-matrix run; local …|
| F-81 | Summary job emitted a second missing-capability-report failure when upstream capability jobs stopped …|
| F-82 | Persistent PowerShell helper used escaped `\\n` text instead of real line boundaries, causing Windows …|
| F-83 | Linux Node 22 capability suite exited with timeout/cancellation classification in run 43084133732; …|
| F-84 | Idle persistent PowerShell helper kept the Windows host process alive, so a capability file that …|
| F-85 | Documentation drift after 1.3.10: CAPABILITIES still labelled Patch M in progress, ROADMAP debt …|
| F-86 | `npm ci` reports 4 moderate advisories in the full dependency tree (minimatch via Stryker, qs via …|
| F-87 | CAPABILITIES intro still cited 1.3.10 / `78a47fd` after the 1.4.x releases | **closed in 1.5.0 …|
| F-88 | Maintainer has not yet pasted the `os: all` capability-matrix run ID that closes Patch O | open …|
| F-89 | 1.5.7 failed the formatter gate (3 files) and its printed form would exceed 140 characters in …|
| F-90 | `DOCUMENTED_TOOLS` in the capability suite lacked `collect_android_device_observations`, failing 4 …|
| F-91 | Two device-text assertions required length ≤ 4096 although `wrapUntrusted` appends a truncation marker …|
| F-92 | `nightly-full-verification.yml` had no default shell, so Windows jobs ran bash-only `run` steps in …|
| F-93 | The mutation job appended the raw 2.6 MB JSON report to `$GITHUB_STEP_SUMMARY` (limit 1 MiB; upload …|
| F-94 | `npm run verify` limited the whole capability file to 90 s; Windows Node 22 ran about 92 s, so the file …|

### Findings (Audit 4, A–D closure review, 2026-11-10)

| ID | Task | Patch / status |
|---|---|---|
| F-18 | Patch A text said "nine environments" next to "(6 environments)" | closed in 0.2.0-beta.7 |
| F-19 | Patch A has no recorded green run on macOS and Windows | closed in 0.2.0-beta.8 (A–D closure run …|
| F-20 | `withProcessResourceLimits` success and cleanup paths untested | closed in 0.2.0-beta.7 (fake cgroup …|
| F-21 | `detect_resource_anomalies` had no behavioral tests | closed in 0.2.0-beta.7 |
| F-22 | `OBSERVE` was identical to `READ_ONLY` | closed in 0.2.0-beta.7 (verified-ownership sampling) |
| F-23 | Monitor, Diagnostic and Compare modes were not checked and behaved alike | closed in 0.2.0-beta.7 |
| F-24 | R-06 closed while 186 lines exceeded 140 characters | closed in 0.2.0-beta.7 |
| F-25 | Stale unchecked 0.2 checklists contradicting delivered work | closed in 0.2.0-beta.7 |
| F-26 | Evidence capability check mixed a verified result with an open limitation | closed in 0.2.0-beta.7 |
| F-27 | ARCHITECTURE marked implemented fact categories as planned | closed in 0.2.0-beta.7 |
| F-28 | AUDIT statuses out of date (F-07, F-11, F-12, F-17, R-06, R-09) | closed in 0.2.0-beta.7 |
| F-29 | Any Benchmark or Validation record promoted a hypothesis, whatever its content | closed in 0.2.0-beta.7 |
| F-30 | Process, Memory, CPU, I/O and Binary evidence could only be typed in by hand | closed in 0.2.0-beta.7 …|
| F-31 | The research-cycle trial used hand-written evidence | closed in 0.2.0-beta.7; real external …|
| F-32 | `docs/MCP.md` repeated a sentence | closed in 0.2.0-beta.7 |
| F-33 | R-03, R-05 and F-16 still open although patches C and D read as delivered | partly closed: F-16 closed …|

### Findings (Audit 5, CI evidence for 0.2.0-beta.7, 2026-11-10)

| ID | Task | Patch / status |
|---|---|---|
| F-34 | Windows timeout run reported `processesTerminated: 0` (finalized before the tree kill ended) | B/C, …|
| F-35 | Windows tree kill: one PowerShell per victim and a full table with command lines | B/C, closed in …|
| F-36 | Windows `inspectProcess` enumerated every process for one PID | B (F-08, Windows part), closed in …|
| F-37 | Four Windows checks assumed Linux timing | C/D tests, closed in 0.2.0-beta.8 (delays and windows …|
| F-38 | No single copyable closure record from the A–D closure workflow | closed in 0.2.0-beta.8 |

### Findings (Audit 6, A–D closure run of 0.2.0-beta.8, 2026-11-10)

| ID | Task | Patch / status |
|---|---|---|
| F-39 | Profile-mode and `OBSERVE` unit tests assumed Linux sample cost (3–4 samples in 600–1000 ms) | C/D …|
| F-40 | A closure cell that failed before the capability suite left no log and no row in the record | closed in …|
| F-41 | Windows: the research-cycle benchmark delay (150 ms) was below the start-up noise of a Windows process …|

### Findings (Audit 19, roadmap and documentation consolidation, documentation-only, 2026-11-11)

| ID | Task | Patch / status |
|---|---|---|
| F-72 | ROADMAP structure and status drift: a stale A–P dependency table without Q, no working checklist for …|
| F-73 | Cross-document drift: README tool count (34 versus 60), CAPABILITIES header and MCP row, mixed Windows …|
| F-74 | Approved tasks (R-10, R-11, R-12, R-14, R-15, R-20 and others) stayed assigned to completed patches …|
| F-75 | Two action references in `supply-chain.yml` are tags, not SHAs; the R-03 check shows 🚧 although R-03 …|

### Recommendations

| ID | Task | Patch |
|---|---|---|
| R-01 | Mutation testing (Stryker) on pure modules | **D** (closed in 1.3.10; baseline 47.72 %) |
| R-02 | Threat model and prompt-injection hardening (`untrustedContent` wrapper, length caps, adversarial …|
| R-03 | Pin GitHub Action SHAs | closed in **1.0.1** for the workflow action refs of that time; **reopened by …|
| R-04 | Fuzz and property tests (`fast-check`, devDependency) for parsers | partial in 0.2.0-beta.6: …|
| R-05 | Static gates: linter and formatter, `knip`, `jscpd`, own-line size gate | partial in 0.2.0-beta.6: …|
| R-06 | Reformat dense files, formatter check in the structure workflow | closed in 0.2.0-beta.7 (beta.6 had …|
| R-07 | Contract-first MCP: one definition generates `tools/list`, [MCP.md](MCP.md) and schemas; compact/full …|
| R-08 | MCP prompts and resources; `reverse setup` for Claude Code, Codex, Cursor, Gemini CLI with dry run and …|
| R-09 | `reverse doctor` | closed in 0.2.0-beta.6 |
| R-10 | Existing parsers and tools as opt-in providers (lief/goblin, objdump/readelf, rz-bin, capa, yara-x, …|
| R-11 | Hardening-flag report (PIE, NX, RELRO, canary, CFG, ASLR) | **E**; not delivered; PE flags reassigned …|
| R-12 | Profile ingestion in standard formats (perf, pprof, `.cpuprofile`, Speedscope, Firefox Profiler); …|
| R-13 | Statistics: bootstrap intervals, Mann-Whitney with Hodges-Lehmann shift, effect size, MAD outliers, …|
| R-14 | Tamper-evident evidence: per-session hash chain, Merkle root, Ed25519 signature, `reverse export` / …|
| R-15 | Golden results and the three reference trials as manual CI jobs | **J**; N/Linux closed 1.3.6; **P L0 …|
| R-16 | Node support window: drop Node 20, `engines` and matrix to 22 and 24 | closed in 0.2.0-beta.3 |
| R-17 | Node built-ins instead of code: `util.parseArgs`, `AbortSignal.timeout`, `fs.glob`, test coverage, …|
| R-18 | Distribution: `npx` entry, install scripts that only check Node and print configuration, optional …|
| R-19 | Windows and macOS metric parity: persistent helpers instead of a fork per sample; `typeperf`/ETW and …|
| R-20 | Sandbox for executed targets under `CONTROLLED_EXECUTION` (bwrap/unshare, sandbox-exec, Job …|
| R-21 | Aether autonomous Reverse evolution: model-proposed patch, isolated worktree, baseline/candidate tests …|


### Process governance (Audit 62)

| ID | Task | Status |
|---|---|---|
| AETHER-01 | Remediate Aether state-test isolation, incomplete graph indexing, reflection/ledger growth, TRACE …|
| DOC-01 | Mandatory autonomous execution loop, exact-SHA CI follow-through, genuine-blocker protocol and …|

### Goal gaps (Audit 2, approved 2026-11-09)

| ID | Task | Patch |
|---|---|---|
| G-01 | Compatibility diagnosis with evidence per cause | **M** |
| G-02 | Legacy formats and toolchains, by platform wave | **M** |
| G-03 | Execution-environment providers, snapshots, works/fails matrix | **M** (introduced), extended in N–Q |
| G-04 | Behavior capture and replay, coverage, normalization, old-versus-new comparison | **M** (introduced), …|
| G-05 | Function equivalence lab (emulation, differential and property tests) | **M** (introduced), extended in …|
| G-06 | Migration strategy advisor | **M** (introduced), extended in N–Q |
| G-07 | Authorized-use and legal scope policy (first item of M) | **M** |
| G-08 | Single ordered product sequence: Windows, old Linux, Classic Mac/early macOS, legacy Android, newer …|
| G-09 | Target-platform and era support matrix in `CAPABILITIES.md` | **M** |
| G-10 | Behavior-preservation report with levels L0–L3 | **M** (introduced), extended in N–Q |

### Hypotheses, analogy and authorization (Audit 3, approved 2026-11-09)

| ID | Task | Patch |
|---|---|---|
| H-01 | Hypothesis ledger record type with provenance, confidence, status and the promotion rule | **D** |
| H-02 | Fact category 3 redefined; MCP marks `kind: "hypothesis"`; hypotheses never stored as evidence or mixed …|
| H-03 | `SimilarityProvider` contract; Ghidra Function ID and BSim adapters; no embedded corpus | **F** …|
| H-04 | Deterministic legacy detectors first; analogy tag only with confidence and deterministic basis | **M** |
| H-05 | Authorized-use policy: open-source software or full consent of developers and rights holders only | …|
| H-06 | Corpus policy: hashes and signatures only, source and license per entry, no third-party binaries, local …|
| H-07 | Oracle rule: no synthesis or reconstruction above L0 without an oracle; provenance for generated code | …|
| H-08 | Reference corpus with ground truth and matcher precision/recall/calibration metrics | **M** …|
| H-09 | Agent prompts, skill section and evaluation harness for hypothesis discipline | **L** |
| H-10 | Authorization record stored in research sessions and reports | **M** |

---

## Release history

### Version index

One line per release, oldest first. Details are in the patch records above and the release sections below.

| Version | Patch / content | Record |
|---|---|---|
| 4.0.0 | Decimal release baseline; canonical repository split; sevenfold Gemini/evolution budgets | …|
| 4.1.0 | Candidate-generation hardening (search/replace edits, bounded repair, early applicability check); …|
| 4.2.0 | Fix state-size test for the evolution sandbox, which omits `aether/memory` and `aether/state` by …|
| 4.3.0 | Fix six-hourly status digest publishing (`gh` had no repository context) | Exact-SHA Actions …|
| 4.4.0 | Mark production-workflow-text tests as not applicable in the isolated lab …|
| 4.5.0 | Record the T2-03 finding: the S3 PSI limit is unreachable with E0–E3 evidence (documentation …|
| 4.6.0 | Two-stage T2-03 gate (admission PSI 0.30, publication PSI 0.15 with E4), per-attempt phase …|
| 4.61.0 | Evolution launch plan (docs) | Exact-SHA Actions verification pending |
| 4.62.0 | Launch-plan answers (docs) | Exact-SHA Actions verification pending |
| 4.63.0 | ACE B1-B4, lab A1 (docs) | Exact-SHA Actions verification pending |
| 4.60.0 | Owner report format rule (docs) | Exact-SHA Actions verification pending |
| 4.59.0 | Attempt ceiling 300 | check pending |
| 4.58.0 | EV-11 predictor selection, test lane | check pending |
| 4.57.0 | AD-1 Self-Model snapshot | check pending |
| 4.56.0 | Wave H plan (docs only) | check pending |
| 4.55.0 | Ceiling 250, D-5 (4.55) | check pending |
| 4.54.0 | C3 confirmed (4.54) | check pending |
| 4.53.0 | EV-11: 20 scored attempts, better than base (4.53) | check pending |
| 4.52.0 | Digest, audit 2 (4.52) | check pending |
| 4.51.0 | One task ledger: NEXT.md, tested (4.51) | check pending |
| 4.50.0 | Audit fixes: chat context size, stale versions | check pending |
| 4.49.0 | Attempts 97-100 | check pending |
| 4.48.0 | Attempts chain inside the job | check pending |
| 4.47.0 | Self workflow_run chain (rejected) | check pending |
| 4.46.0 | Trim CHANGELOG | Exact-SHA Actions verification pending |
| 4.45.0 | Attempt 93 | Exact-SHA Actions verification pending |
| 4.44.0 | Attempts 91-92 | Exact-SHA Actions verification pending |
| 4.43.0 | Canonical candidates before the pre-screen (EV-09); baseline validation cache (B2/CG-05) | Exact-SHA Actions verification pending |
| 4.42.0 | Attempt 90: first exact-count E4 | Exact-SHA Actions verification pending |
| 4.41.0 | Sandbox validation names the files with formatting drift (attempt 89) | Exact-SHA Actions verification pending |
| 4.40.0 | Pre-screen ranks candidates with an overlong line last (attempt 88) | Exact-SHA Actions verification pending |
| 4.39.0 | Drop exact-count pairs without an editable hot spot (EV-08); `no_exact_ops_headroom` | Exact-SHA Actions verification pending |
| 4.38.0 | Add `tests/analysis-source.test.ts` (second tested_by relation for the M-05 hot spot); record attempt 86 (EV-08/EV-09) | Exact-SHA Actions verification pending |
| 4.37.0 | Record attempt 85 (attribution observed on GitHub) | Exact-SHA Actions verification pending |
| 4.36.0 | EV-08 attribution steering, EV-09 mutation operators, EV-11 calibration | Exact-SHA Actions verification pending |
| 4.35.0 | Record attempt 83 (exact ops observed on GitHub) | Exact-SHA Actions verification pending |
| 4.34.0 | Pre-screen ranks behaviour-changing candidates last | Exact-SHA Actions verification pending |
| 4.33.0 | Offer exact-ops (M-04..M-06) pairs first in the test lane | Exact-SHA Actions verification pending |
| 4.32.0 | EV-07 exact-ops E4, B4 fitness, B5 shadow outcome predictor, Wave G plan | Exact-SHA Actions verification pending |
| 4.31.0 | archive/ files renamed to NAME_arch and frozen | Exact-SHA Actions verification pending |
| 4.30.0 | EV-06: baseline CPU profile in prompts; E4 digest covers evidence | Exact-SHA Actions verification pending |
| 4.29.0 | B3/CG-06: candidate pre-screen by E4 in the test lane | Exact-SHA Actions verification pending |
| 4.28.0 | EV-05: in-process timing for M-04…M-06 E4 measurement | Exact-SHA Actions verification pending |
| 4.27.0 | EV-04: measurement context for planner and editor prompts | Exact-SHA Actions verification pending |
| 4.26.0 | EV-03: E4-measurable (metric, target) pairs in the test lane | Exact-SHA Actions verification pending |
| 4.25.0 | First test_validated cycle; CG-13 type-check repair; metric-aware E4 | Exact-SHA Actions verification pending |
| 4.24.0 | B1: E4 producer on real sandbox trees in the test lane (shadow) | Exact-SHA Actions verification pending |
| 4.23.0 | EV-02 test-lane admission prefilter; G4 seeded-control noise fix | Exact-SHA Actions verification pending |
| 4.22.0 | ROADMAP and NEXT condensed (originals in archive/) | Exact-SHA Actions verification pending |
| 4.7.0-4.21.0 | Candidate-lane hardening, E4 producer, sandbox and workflow fixes, documentation condensation (details: CHANGELOG, archive) | Exact-SHA Actions verification pending |

Releases 0.1.0 to 3.1.71: see `archive/CHANGELOG_to_4.18_arch.md` and `archive/docs/ROADMAP_pre_4.22_arch.md`.

### 0.2 — Deep Process & Performance Intelligence

Priorities: Process Manager, Performance Profiler, Evidence Engine and Benchmark Engine. This release is not about adding more analyzers.

**Advanced Process Inspector**
- [x] PID, PPID and process tree; executable, launch arguments, uptime, thread count
- [x] RSS, virtual memory, CPU utilization and accumulated CPU time where exposed, disk I/O
- [x] Open file descriptors where available; child-process detection
- [x] Detection of processes consuming disproportionate resources
- [x] Observation over a given interval, not only a point-in-time snapshot
- [x] Linux `/proc` metrics with clear units and per-process CPU deltas
- [x] Windows CIM and macOS `ps` sampling adapters (metric parity remains limited)

**Time-Series Performance Profiler**
- [x] Sampling at a configured frequency: interval CPU, RSS/VMS, peak RAM and memory change, CPU time, read/write I/O, thread count where exposed
- …

(Condensed in 4.22; full section: `archive/docs/ROADMAP_pre_4.22_arch.md`.)

### 0.3 — static analysis and providers

- [x] Parse ELF program/section headers and symbol tables (Patch E)
- [x] PE sections/imports/exports and Mach-O load commands (Patch E)
- [x] Function discovery from symbols/exports and import-edge graph (Patch E); full CFG, duplicated/unused-component proof remain for provider engines (F)
- [x] Dependency lockfile parsers and transitive/lock-only nodes (Patch E); size/resource impact and replacement recommendations remain limitations
- [x] Provider contract tests and executable discovery (Patch F)
- [x] Real, opt-in Ghidra and Rizin adapters with integration tests (Ghidra as the main deep-analysis engine, Rizin as the alternative) (Patch F)


(Per-release maintenance sections 1.2.0 to 3.1.x were removed from this file; originals in `archive/docs/ROADMAP_arch.md`.)

## Core development order and completion criteria

Overall order: assemble a standalone version with MCP; implement profiling; implement Benchmark and Validation; integrate with the external AI agent (MCP connection, instructions and skills, context passing, control of experiment sequence and re-checks); verify on real applications. Do not try to build everything at once; build a working compact core first and extend it gradually.

The core is considered ready for first production use when it:

1. investigates supported binary formats;
2. determines source structure and potential problems;
3. obtains data about running programs;
4. measures CPU and RAM;
5. finds confirmed hot spots;
6. determines components and versions of dependencies;
7. compares before and after through benchmarks;
8. verifies that behavior is preserved;
9. ties conclusions to real data through evidence;
10. exposes its tools to the external agent through MCP;
11. limits execution and resources;
12. allows new analyzers to be connected.

Trials cover at least two scenarios: detecting a real performance problem, and verifying an optimization with a measurable result. Three things are never traded for size: Evidence (otherwise the agent decides on unreliable assumptions), Profiler plus Benchmark (otherwise optimization effectiveness cannot be established objectively), and Validation (otherwise a faster but broken program can result).


## Debt register (updated 2.0.6 / Audit 36; historical 1.4.2 / Audit 27 text retained below where still accurate)

Authoritative narrative: **Audit 27**. Summary:

(Full text: archive/docs/ROADMAP_arch.md.)

