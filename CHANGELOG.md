## 4.63 — Launch plan: ACE B1-B4 and lab A1 progress

- Documentation only. `docs/EVOLUTION_LAUNCH_PLAN.md` and `NEXT.md` (H4, H5) record ACE 0.13-0.17 (B1 ladder runs, B2 drill and its finalizer finding, B3 reuse note, B4 Brier 0.0961 against 0.1332 on 42 attempts, shadow only) and lab 4.69-4.72 (proposal drafting reaches the verifier; no PR yet). The ROADMAP version index rows 4.7-4.21 are merged into one row (docs size budget). No code or setting changed; `evolution_enabled=false`.

## 4.62 — Owner answers for the launch plan

- Documentation only. Owner answers of 2026-12-12 recorded in `docs/AETHER_TRACE_DECISIONS.md` and `docs/EVOLUTION_LAUNCH_PLAN.md`: A5 yes, assistant merges lab proposal PRs after a green verifier, lab cadence 6 entries and budget 192 (lab 4.68), C3 closed without reordering. C2 recorded from the attempt archive: exact-count E4 first at attempt 90 (`48855923817`), 36 attempts with it by attempt 136; wall-time E4 rejected in all 42 scored attempts. No code or setting changed; `evolution_enabled=false`.

## 4.61 — Evolution launch plan

- Documentation only. New `docs/EVOLUTION_LAUNCH_PLAN.md` (done items with evidence, remaining tasks A1-D5, the explicit D-6 step), Wave H statuses refreshed, the stale ceiling 250 corrected to 300 in `NEXT.md` and `docs/AETHER_EVOLUTION.md`. No code or setting changed.

## 4.60 — Owner report format rule

- Documentation only. `AGENTS.md` section 13 records the owner rule of 2026-12-12: replies are extremely short; if all stage tasks were done without remarks, only that is said. No code or setting changed.

## 4.59 — Owner decision of 2026-12-12: attempt ceiling 300

- Owner command, quoted: "подними потолок до 300". The test-evolution attempt ceiling is 300 (was 250): workflow guard (`attempts < 300`, remaining budget text), `MAX_ATTEMPTS`, `scripts/aether-chain-attempts.sh`, and the tests that pin those values (`test_workflow_safety.py`, `test_self_model.py`: expected ceiling and remaining count). `aether/state/test_evolution_trial.json` still says 250 until the next attempt writes it; it was not edited by hand.
- Unchanged: `evolution_enabled=false`, allowlist, protected paths, Critic threshold, sandbox limits, rollback, D-5 100 runs per week, self-triggered attempts. Used at this point: 132 of 300.

## 4.58 — EV-11: predictor selection in the test lane (owner decision 2026-12-12)

- `outcome_predictor.select_pairs` keeps the top 2 admitted (metric, target) pairs when the calibration gate holds (≥ 20 scored attempts, `better_than_base`, ≥ 3 targets); otherwise all admitted pairs stay. `experiment._apply_predictor_selection` applies it only in the test lane before the model call and records `details.predictor_selection`. Setting `grounding.predictor_selection: test_lane`; removing it turns the selection off. A predictor failure falls back to all admitted pairs.
- It only narrows a set the EV-02 admission forecast already approved: no gate, threshold, allowlist, `max_changed_files` or `evolution_enabled=false` changed. At 4.57 the gate held (33 scored, 3 targets, Brier 0.084 vs 0.607).
- Tests: `tests/aether/test_predictor_selection.py` (11). Risk to watch: narrowing can concentrate on `analysis-source.ts`; the second pair is kept for exploration. Exact-SHA verification pending.

## 4.57 — AD-1 / H1: Self-Model snapshot

- `aether/core/self_model.py` builds `aether-self-model@1` from existing files (attempt archive, settings, drives): attempts by status and target, ceiling and remaining, autonomy flags, shadow predictor calibration, budgets. Deterministic, no LLM, network or clock (`as_of` is the last recorded attempt); writes only where asked, never inside `aether/state` or `aether/memory`. It changes no selection, gate or setting.
- First snapshot at 123 attempts: 33 scored, 3 targets, Brier 0.084 vs base 0.607, fitness MAE 0.062 vs 0.135 (`better_than_base` true). The H2 numeric gate is met; enabling selection still needs the owner.
- Tests: `tests/aether/test_self_model.py` (7). Not changed: gates, Critic, `evolution_enabled=false`. Exact-SHA verification pending.

## 4.56 — Wave H plan with the Cognitive_Lab

Docs only. NEXT.md Wave H (H0-H6) records the owner-accepted plan: the lab is the critical path, ACE runs in parallel in shadow, production autonomy is unchanged (`evolution_enabled=false`, no widened paths). No product code or test changed.

## 4.55 — Owner decisions of 2026-12-12: ceiling 250, D-5 budget

- Owner command 2026-12-12, quoted: "все твои рекомендации я принимаю и утверждаю, примени их прямо сейчас". Production changes from it: the attempt ceiling is 250 (workflow guard, `MAX_ATTEMPTS`, chain script, tests; was 147); D-5 `verification_runs_per_week` is 100 (`verification_cost.py`; the two test assertions that expected `None` now expect 100). `evolution_enabled=false`, allowlist, `max_changed_files`, protected paths, Critic threshold, sandbox, remote checks and rollback are unchanged. Production publication still fails closed.
- Decisions recorded in `docs/AETHER_TRACE_DECISIONS.md` (D-1, D-5) and `docs/EXECUTION_STATE.md`; D-6 stays off until 5 accepted lab candidates with E4 evidence and no regression in 48 hours.
- Not changed: gates, thresholds, allowlist, protected paths, sandbox limits, remote checks, rollback, `evolution_enabled=false`.

## 4.54 — C3/WF-03 confirmed on GitHub

- Documentation only. After 4.52 the digest ran three times from `workflow_run` (03:00-03:02 UTC on 2026-12-12): `48922575352` collected the status and updated tracking issue 63, and the next two (`48922753841`, `48922778166`) skipped as fresh, so the guard works. The scheduled trigger itself is still unreliable on GitHub.
- Not changed: gates, thresholds, allowlist, protected paths, sandbox limits, remote checks, rollback, `evolution_enabled=false`, the 147 ceiling.

## 4.53 — EV-11: 20 scored attempts

- Documentation only. At attempt 108 (`48918633534`) `outcome_forecast.calibration` reached `scored=20` with `better_than_base=true` (Brier 0.139 against 0.674, fitness MAE 0.099 against 0.162). Limits: shadow predictor; nearly all attempts target `analysis-source.ts`, so outcomes are uniform and a base rate is easy to beat; selection by the predictor stays off until the owner agrees (owner decision list).
- Not changed: gates, thresholds, allowlist, protected paths, sandbox limits, remote checks, rollback, `evolution_enabled=false`, the 147 ceiling.

## 4.52 — Digest refresh after attempts; audit 2 decisions; archive copy

- C3/WF-03: GitHub ran no scheduled digest from 2026-12-11 09:13 UTC (earlier ones failed before the 4.12 fix). `aether_six_hourly_digest.yml` now also runs after "Aether sleep" and "Aether controlled test evolution", skipping when the tracking issue was updated less than five hours ago. Test: `test_status_digest_also_refreshes_after_attempts_but_not_more_than_every_five_hours`. Not verified on GitHub yet.
- EV-09: attempts 100, 101 and 106 were not candidate failures: `origin/main moved; refusing stale test candidate` (my pushes during the run; so was 94). The guard stays. No operator for `benchmark-*.ts`: ops attribution lists no exact operations there (only `analysis-source.ts` 389, `analysis-binary.ts` 5, `analysis-dependencies.ts` 10), and M-03 is wall time.
- Owner audit 2 stored as `archive/AUDIT2_MOTIVATION_AND_SELF_IMPROVEMENT_arch.md`; decisions in `docs/AETHER_MOTIVATION.md` section 13 and NEXT.md AD-1 to AD-3 (planned, nothing built).
- Not changed: gates, thresholds, allowlist, protected paths, sandbox limits, remote checks, rollback, `evolution_enabled=false`, the 147 ceiling.

## 4.51 — One task ledger

- Owner question 2026-12-12: lists of done and planned tasks drift apart between documents. Protocol (`docs/INDEX.md` rule 2): `NEXT.md` is the only ledger (table row or `- Done:` line); other documents cite ids without a status. New test `test_task_ids_have_one_ledger_in_next_md` checks that ids cited in ROADMAP, EXECUTION_STATE and AETHER_EVOLUTION exist in NEXT.md and that ids listed as delivered in EXECUTION_STATE are done there.
- Found by the test: EXECUTION_STATE listed EV-11 as delivered while NEXT.md has it in progress; the line now names the scorer and says the task stays open. ROADMAP has no rows for several ids (EV-10, WF-03, WF-04) that NEXT.md holds; that is allowed, the reverse is not.
- Not changed: gates, thresholds, allowlist, protected paths, sandbox limits, remote checks, rollback, `evolution_enabled=false`, the 147 ceiling.

## 4.50 — Audit fixes: chat context size, stale versions in documents

- BUG-01 (owner audit, confirmed): `aether-api/worker.js` sent the last ten messages, and ten replies of 12000 characters exceed GitHub's 65535-character `workflow_dispatch` payload once sealed (UTF-8, AES-GCM, Base64), so the message would be marked failed. `fitContext` now drops the oldest messages (and cuts a single oversized one) until the estimated sealed size is at most 60000 characters. Tests: new `test_conversation_context_is_fitted_to_the_github_dispatch_limit` runs the function in Node; the expectation in `test_private_messages_are_encrypted_before_workflow_dispatch` changed from the literal `list.slice(-10)` call to `fitContext(text,list)` because the code changed.
- DOC-01/02 (confirmed): NEXT.md named 4.6 as current and `docs/ARCHITECTURE.md` named 3.1.71; both now point to `package.json`, ROADMAP and NEXT.md instead of repeating a number. DOC-03: `docs/INDEX.md` lists five status words; new test `test_documents_do_not_state_a_stale_product_version_as_current` checks NEXT.md, ARCHITECTURE.md, README.md and ROADMAP.md against `package.json`. Not done: a line-by-line status review of CAPABILITIES.md and AETHER_ARCHITECTURE.md.
- Not changed: gates, thresholds, allowlist, protected paths, sandbox limits, remote checks, rollback, `evolution_enabled=false`, the 147 ceiling.

## 4.49 — Record the chain on GitHub: attempts 97-100, first baseline cache hits

- Documentation only. After `8b183c4` one push run (`48916359812`) ran attempts 97, 98, 99 and 100 in one job (about 7 minutes apart, evidence committed after each, no push needed); the chain and its guards work. Attempts 97-99 were `test_validated` on `analysis-source.ts`; attempt 100 was `rolled_back` (every pre-screen candidate failed the wall-time sign test; the ops effect was only 0.238 for the three candidates that time).
- B2 confirmed on GitHub: `baseline_cache_hit=1` in attempts 98 (reuse 1) and 99 (reuse 2); attempt 100 re-validated (reuse limit 2) and wrote a new entry. Attempt 96 (scheduled run) also hit.
- EV-11: `calibration.scored` is 14 of 20, `better_than_base` still false (Brier 0.198 vs 0.711, fitness MAE 0.135 vs 0.168; the flag waits for 20). C3/WF-03 still unverified: no scheduled digest ran since 09:13 UTC on Dec 11.
- Not changed: gates, thresholds, allowlist, protected paths, sandbox limits, remote checks, rollback, `evolution_enabled=false`, the 147 ceiling.

## 4.48 — Attempts chain inside the job

- Owner request 2026-12-12: the next attempt starts right after the previous one. 4.47 (`c8cccbc`) listed the workflow in its own `workflow_run`; GitHub rejected the file (push run `48915050517`, no jobs, so no attempt ran) and that design was removed. New design: the job step "Chain further attempts" runs `scripts/aether-chain-attempts.sh`, up to 3 more attempts in the same job (same lock, 90-minute timeout, no push, no dispatch). Before each it re-checks the 147 ceiling, stops if an attempt recorded nothing and stops after three attempts in a row without `test_validated`; evidence is committed after each. Extra attempts upload no per-attempt artifact (state is committed). Same tree, so the baseline cache (B2) can hit.
- Tests: `test_workflow_safety.py` has a structural test for the step and script; the 4.47 route tests were removed with that design. Not verified yet: the chain on GitHub.
- Not changed: gates, thresholds, allowlist, protected paths, sandbox limits, remote checks, rollback, `evolution_enabled=false`, the 147 ceiling.

## 4.47 — Attempts chain without a push (failed design)

- `workflow_run` on the workflow itself plus route tests; GitHub reported a workflow file issue and no attempt ran from `c8cccbc`. Superseded by 4.48.

## 4.46 — Trim CHANGELOG to its size budget

- Documentation only. The lab CHANGELOG reached 24667 bytes (limit 24000) with 4.45 and the lab docs-budget test failed on `06479cd`; the entries 4.25-4.27 were removed from both repos (see `git log -- CHANGELOG.md`). The test was not changed. Lesson: the push of 4.45 in the lab was not gated on the preflight result; every push is now gated on it.
- Not changed: gates, thresholds, allowlist, protected paths, sandbox limits, remote checks, rollback, `evolution_enabled=false`, the 147 ceiling.

## 4.45 — Record attempt 93: no baseline cache hit yet

- Documentation only. Attempt 93 (`48863778694`, base `5e39670`, 4.44.0) was `test_validated` and reproduced the exact-count E4 on `analysis-source.ts` (0.475, 7/7). The baseline cache missed: the key covers every committed file outside `aether/state` and `aether/memory` (the sandbox tests read docs and sources), so any docs or code commit changes it. A hit needs two attempts on one tree, for example one started by the sleep `workflow_run`. The cache is therefore a steady-state saving, not a saving for attempts that follow a push. Walk-forward scored 10 attempts of the 20 needed.
- Not changed: gates, thresholds, allowlist, protected paths, sandbox limits, remote checks, rollback, `evolution_enabled=false`, the 147 ceiling.

## 4.44 — Record attempts 91 and 92: E4 reproduced

- Documentation only. Attempts 91 (`48858001160`, 4.42.0) and 92 (`48860220216`, 4.43.0) both steered to `analysis-source.ts` and chose `read_file_direct`: ops effect 0.475, 7/7 wins, floor 0, correctness unchanged, three E4 items each, identical to attempt 90, so the exact-count result is deterministic and reproduced (EV-08). Attempt 92 was the first with canonical candidates (all three pre-screen candidates `e4_produced`, style ok) and the first to store a baseline cache entry (a miss, 53 s); the first cache hit is still unverified.
- Finding: the `*/15` cron of the attempt workflow fired once today (04:22 UTC), so attempts start only from pushes and from the sleep `workflow_run`; a cycle takes 5.2 to 5.5 minutes.
- Not changed: gates, thresholds, allowlist, protected paths, sandbox limits, remote checks, rollback, `evolution_enabled=false`, the 147 ceiling.

## 4.43 — Canonical candidates before the pre-screen; baseline validation cache

- EV-09: `evolution._canonicalize_generations` runs the canonical printer on each candidate text before the E4 pre-screen, so the measurement and the 140-character style check see the form that will land (attempts 88 and 89 rolled back for an overlong line and format drift). The later formatting step is unchanged and idempotent.
- B2/CG-05 (approved task; owner request 2026-12-11 to speed up attempts): the test lane reuses a passing baseline sandbox validation when the key matches. The key is the git tree without `aether/state` and `aether/memory` plus the validation script text (a key on the exact SHA never hits, because every attempt commits state). A pass is reused at most twice and for 24 h; failures are never cached; production never uses it; candidate validation, Critic, T2-03 and remote checks are unchanged. Cached seconds feed the same 2x runtime check. Entry: `baseline_validation_cache` in `test_evolution_trial.json`, `phase_timings.baseline_cache_hit`.
- Tests: `test_baseline_cache.py` (new). Four source-order tests (`test_candidate_gates`, `test_candidate_prescreen`, `test_candidate_generation`, `test_workflow_safety`) matched the literal call `baseline_validation=_validate_sandbox_tree(baseline_root)`; the call is now `_baseline_validation_with_cache(...)`, so their needle changed with the same ordering assertions, and the wrapper test checks that it still delegates to `_validate_sandbox_tree`.
- Not changed: gates, thresholds, allowlist, protected paths, sandbox limits, remote checks, rollback, `evolution_enabled=false`, the 147 ceiling.

## 4.42 — Record attempt 90: first exact-count E4 evidence

- Documentation only. Attempt 90 (`48855923817`, base `3ae88e5`, 4.41.0) steered to M-05 `analysis-source.ts` after the nightly index admitted it (3 evidence items, robustness 0.964; T2-03 unchanged). The pre-screen chose the deterministic operator `read_file_direct`: 47.5% fewer file-system operations, 7/7 interleaved wins, p 0.0078, noise floor 0, correctness digest unchanged, three E4 items in `details.e4_shadow.ops`. Remote checks passed on test ref `46135bc` (`48857129645`, `48857132981`, `48857137127`, `48857140898`); the ref was deleted and verified.
- Honest limits: test lane and shadow only, nothing merged to `main`; the wall-time metric showed no effect (0.026 below floor 0.077), so the top-level `e4_shadow.status` is `rejected`; fewer operations do not prove a speedup; the production publication gate still fails closed.
- Not changed: gates, thresholds, allowlist, protected paths, sandbox limits, remote checks, rollback, `evolution_enabled=false`, the 147 ceiling.

## 4.41 — Sandbox validation names the files with formatting drift

- Attempt 89 (`48854719616`, 4.40.0, `benchmark-engine.ts`, M-03) was `rolled_back`: all three pre-screen candidates carried a line over 140 characters and the sandbox `format_check` failed, but the kept tail was cut base64 and the file was unknown. `failure_summary` now says `format drift: <files>` (payload dropped). Test added in `test_evolution.py`.
- Finding: wall-time pairs (M-03 targets) currently produce candidates that fail style gates; the 4.39 change moved attempts from validated-but-useless (`analysis-binary.ts`) to rolled back. Both give no E4; the real unlock remains admitting `analysis-source.ts` (nightly index) for the exact-count path.
- Not changed: gates, thresholds, allowlist, protected paths, sandbox limits, remote checks, rollback, `evolution_enabled=false`, the 147 ceiling.

## 4.40 — Pre-screen ranks candidates with an overlong line last

- Attempt 88 (`48853395746`, 4.39.0) showed the 4.39 path working on GitHub (`exact_ops_dropped`, wall-time pair `benchmark-suite.ts` M-03) and was `rolled_back`: the chosen candidate had a source line over 140 characters and failed the capability size gate after a 48 s sandbox run. `candidate_prescreen` now records `style_ok` per candidate and never prefers one with an overlong line. The size gate itself is unchanged. Test added in `test_candidate_prescreen.py`.
- Attempts 86 and 87 were `test_validated` (10th, 11th) without E4. Not changed: gates, thresholds, allowlist, protected paths, sandbox limits, remote checks, rollback, `evolution_enabled=false`, the 147 ceiling.

## 4.39 — Drop exact-count pairs that have no editable hot spot

- `experiment._steer_prefilter`: when the baseline attribution completed and no exact-count pair has its operations in the target file (attempts 85 and 86 spent a full cycle on M-04 `analysis-binary.ts`, 5 of 3820 operations), the exact-count pairs are dropped and only the admitted wall-time pairs stay; if none remain the lane returns `proposal_only` / `no_exact_ops_headroom` without a model call. An unavailable attribution still keeps the old pairs. Tests: `test_mutation_operators.py` (steer cases extended; the earlier fall-back assertion changed because the fall-back itself changed, not weakened) and `test_experiment.py`.
- This is a narrowing of the offered choices only; every gate is unchanged. A push under `aether/core` also starts the sleep index, which now sees `tests/analysis-source.test.ts`.
- Not changed: gates, thresholds, allowlist, protected paths, sandbox limits, remote checks, rollback, `evolution_enabled=false`, the 147 ceiling.

## 4.38 — Dedicated tests for the source inventory analyzer

- New `tests/analysis-source.test.ts` (6 tests on real temporary trees): counts, excluded and hidden directories, comment-aware import extraction and ranking, manifest handling, the size limit, evidence and limitations. `analysis-source.ts` had one consumer test (`research-cycle.test.ts`) and therefore only two graph evidence items; the admission forecast rejected it (robustness 0.834 < 0.90) although it is the only editable M-05 hot spot. The new test is genuine coverage (a second `tested_by` relation) and also pins the behaviour that EV-09 operators must preserve. No gate, threshold or allowlist changed; whether the target is admitted is decided by the unchanged T2-03 computation after the next sleep index.
- Attempt 86 (`48830783746`, base `64b9706`, 4.37.0, M-04) was `test_validated` (10th); all pre-screen candidates were rejected by E4, steering fell back, no E4 yet. Details in NEXT.md; the attempt log 72-85 moved to `archive/NEXT_attempt_log_72-85_arch.md`.
- Not changed: gates, thresholds, allowlist, protected paths, sandbox limits, remote checks, rollback, `evolution_enabled=false`, the 147 ceiling.

## 4.37 — Record attempt 85 (attribution observed on GitHub)

- Documentation only. Attempt 85 (`48829164031`, base `a8b1ee2`, 4.36.0) was `test_validated`; the operation attribution ran in the real sandbox and the walk-forward calibration scored 3 attempts (not better than base yet). Steering fell back because `analysis-source.ts` is not admitted. Details in NEXT.md.
- Not changed: gates, thresholds, allowlist, protected paths, sandbox limits, remote checks, rollback, `evolution_enabled=false`, the 147 ceiling.

## 4.36 — Attribution steering, mutation operators, predictor calibration

- Owner instruction: continue with EV-08, EV-09, EV-11, B6 and C3. The branch `debug/process-inspector-format` (one old debug commit of 2026-12-10) is gone from `Aether_Reverse`.
- EV-07 fix: the exact count now also counts `FileHandle` methods (`read`, `readFile`, `stat`, `close`); before, an `open` + `fh.readFile` pair was undercounted, which made a faster edit look slower (404 vs 212 after the fix).
- EV-08: `e4_sandbox.attribute_ops` counts exact operations per source file for the baseline; `experiment.steer_by_attribution` keeps only pairs whose target produces at least 20 and 10% of them (`details.ops_attribution`). Finding: M-04 is 3772 of 3811 operations in `core-util.ts` (hashing, not editable); M-05 `analysis-source.ts` is the editable hot spot but fails admission (2 evidence items, robustness 0.834).
- EV-09: `mutation_operators.py` with two tested operators for `analysis-source.ts`; the candidates join the B3 pre-screen before model alternatives. Emulated sandbox: 404 to 212 operations, 7/7 wins, floor 0, digest unchanged.
- EV-11: `outcome_predictor.walk_forward` (Brier score and fitness error against the previous rates) in `outcome_forecast.calibration`. B6: analysed, no code change. C3: the digest failure (`48752016430`) was a missing `GH_REPO`, added in 4.12.0; still unverified.
- Tests: `test_mutation_operators.py`, more cases in `test_outcome_predictor.py`; fixture `tests/aether/fixtures/analysis-source-baseline.ts.txt`. No test changed.
- Not changed: gates, thresholds, allowlist, protected paths, sandbox limits, remote checks, rollback, `evolution_enabled=false`, the 147 ceiling.


Releases before 4.36 were removed from this file (before 4.0 in 4.19, 4.0-4.35 in 4.23-4.61). Use `git log -- CHANGELOG.md` to read them. Do not re-add them.

Full text of every release up to 4.18, including those before 4.0, is in `archive/CHANGELOG_to_4.18_arch.md`.
