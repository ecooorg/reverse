# Plan to the evolution launch

Single detailed plan (owner request 2026-12-12). Goal: self-directed automatic evolution of Aether as early as evidence allows. Production stays `evolution_enabled=false` until D-6. Hard rules never relaxed: no widening of `allowed_evolution_paths`/`max_changed_files`, Critic threshold, protected paths, sandbox limits, remote checks, rollback; no hand edits of `aether/state/`, `aether/memory/`; no secrets in files; Reverse frozen. Task ids match NEXT.md (Wave H). Reports to the owner: extremely short (AGENTS.md section 13).

## 1. Done (recorded)
| Item | Evidence |
|---|---|
| Prod: EV-07..EV-11, self-model AD-1 (4.57), predictor selection (4.58), ceiling 250 (4.55) then 300 (4.59, owner "подними потолок до 300") | CHANGELOG 4.55-4.59; used 132 of 300 |
| Lab 4.61-4.66: LAB-P3 proposal PR (one open PR, never merged by code), LAB-P4 conductor (budget 120 runs/24 h since 4.65), LAB-P5 proposal drafting, Gemini 3.5 to 3.1 fallback (prod already had the cascade), isolation | Evolution_Lab CHANGELOG; CI green on `4b4062fe`; first conductor session `48981056455` (6 of 6 experiments ok); ledger 33 entries |
| ACE 0.3-0.11: heuristic baselines, held-out and three fresh families, cycle-wide budget, strict oracle-query limit, conductor, calibration (flat), report format | Cognitive_Lab CHANGELOG; real ledger `ace-ledger` seq 6, 27 skills |
| Ruleset `protect-ledger-history` (no deletion, no force push) in all three repos, verified `protected=true` for `ace-ledger`, `lab-ledger`, `lab-status`, `main` | owner action 2026-12-12 |
| Owner decisions: D-1 warn, D-2 none, D-3 shared token, D-4 later, D-5 100 runs/week; D-6 off | `docs/AETHER_TRACE_DECISIONS.md` |
| Owner answers 2026-12-12 (4.62): A5 yes (lab acceptance = speedup on 7 interleaved pairs + unchanged correctness digest counts as E4 for H3); the assistant merges `lab-proposal/*` PRs after a green independent verifier and CI; lab proposal turn every 6 entries, worker budget 192/24 h (lab 4.68); C3 closed without reordering | `docs/AETHER_TRACE_DECISIONS.md`; lab CHANGELOG 4.68 |
| C2: exact-count E4 (`e4_shadow.ops` = `e4_produced`) first at attempt 90 (`48855923817`), 36 such attempts by 136; wall-time `e4_shadow.status` rejected in all 42 scored attempts (4-8% runner noise floor, Wave G) | `aether/state/test_evolution_trial.json` history |

## 2. Remaining, in order (A and B run in parallel; C continuous; D after A-C)
### A. Lab evidence (H3) - assistant
| ID | Task | Exit condition |
|---|---|---|
| A1 | Observe the first lab proposal: turn every 6 entries (lab 4.68) with 2 of 3 targets saturated; drafting step runs; PR `lab-proposal/*` opens; nothing merged by code | in progress: drafting ran at 36, 42, 54, 55; one form reached the verifier (`48992926787`, refused: baseline failed); lab 4.69-4.72 added retries with reasons, a registry precheck, a lag-tolerant turn and a clearer reference contract |
| A2 | Assistant merges a proposal PR after a green verifier and CI (owner delegation 2026-12-12); verifies the new target runs in the next session | one new target accepted in the ledger |
| A3 | Registry grows to at least 6 targets, each with accepted entries and recorded speedup | `by_target` in `status.json` |
| A4 | 48 h of unattended conductor operation: no failure streak, no regression of accepted entries, budgets respected | `status.json` history, lab CHANGELOG |
| A5 | H3 exit "5 accepted lab candidates with E4 evidence" | done: owner confirmed the definition 2026-12-12; ledger has 22 accepted entries on 3 targets (`status.json`, 33 entries) |
### B. ACE (H4, then H5) - assistant, shadow only
| ID | Task | Exit condition |
|---|---|---|
| B1 | At least 3 more conductor runs on a new family where experience changes the outcome (not only cost) | done (ACE 0.13): `fresh_v4` ladder learned 2+2+2 in runs `48989809946`, `48989987649`, `48990239637` (seq 7-9), later rungs from earlier runs' skills; empty ledger: 1 of 6 |
| B2 | Failure recovery drill: broken experiment, cancelled run, conductor stop and resume | done (ACE 0.15-0.17): broken `48990136561` recorded nothing; stop `48990935601`, forced resume `48991215126`; finding: a cancel during the producer's last step is still recorded (re-verified, valid); finalizer now refuses producers that ended without success |
| B3 | Reuse boundary check against `prediction.py`, `planner.py`, `evidence.py` (read-only, field mapping) | done: `Cognitive_Lab/docs/ACE_REUSE_BOUNDARY.md` (0.14) |
| B4 | H5 shadow comparison: Brier calibration of ACE against `outcome_predictor.py` on the H1 archive | measured (ACE 0.14): 42 scored, Brier ACE 0.0961, predictor 0.1332, base 0.5489; 36 of 42 on one pair; no use proposed (owner approval needed) |
### C. Production monitoring (H0-H2) - assistant, continuous
| ID | Task | Exit condition |
|---|---|---|
| C1 | Attempts up to 300 (136 used at 4.62); every green exact-SHA check recorded | NEXT.md |
| C2 | First `e4_produced` recorded | done (section 1) |
| C3 | Target diversity in production | done: closed without reordering (owner 2026-12-12); EV-08 attribution leaves one editable hot spot, diversity comes from the lab registry (A3) |
### D. Launch dossier (after A-C) 
| ID | Task | Who | Exit condition |
|---|---|---|---|
| D1 | ELG-1..ELG-9 launch manifest with digest-bound evidence (offline validator exists) | assistant | validator passes |
| D2 | Mandatory drills per `docs/AETHER_EVOLUTION.md`: disposable GitHub rollback failure drill, real model-generated candidate trial with exact-SHA remote checks (R-21) | assistant | recorded run ids |
| D3 | Owner signatures of G3-G7 scenarios (P6-01..P6-09): assistant produces `iteration-evidence`, sends gate/`source_run_id`/`artifact_name`; owner runs workflow "Aether owner iteration evidence signing" | owner | signed evidence verified |
| D4 | D-1..D-5 re-checked at their gates (no change expected) | owner | ADR records |
| D5 | Dossier summary and rollback plan | assistant | one document |

## 3. Launch (D-6)
The assistant says explicitly "time for D-6" when A-D are met. D-6 is a fresh explicit owner instruction; it does not follow from this plan. First live step: smallest allowlist, one attempt at a time, 48 h watch, instant disable by setting `evolution_enabled=false`. D-6' (A3 to A4 promotion) stays a separate decision.

## 4. Keeping this plan true
Update statuses here and in NEXT.md Wave H with each release; closed items move to section 1 with their evidence ids.
