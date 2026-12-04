# Part A. Healer measurement

**System:** PayPilot · **Date:** 2026-12-04 · **Mandate:** Ship it · **Author:** Kristina Nilsson
**Repository:** https://github.com/kristinaskyba/paypilot-hw14 · **Workflow:** `.github/workflows/eval-gate.yml` · **Agent:** `evals/agent/triage.py` · **Agent model:** `anthropic/claude-haiku-5.5` (via OpenRouter)

## Prediction before step 1

*Written on 2026-12-04, before any red build was collected or labeled and before any healer run.*

| What I predict | Now | After step 5 |
| --- | --- | --- |
| On how many of the six builds the healer names the hypothesis correctly | 4 / 6 | 6 / 6 |
| How many heal proposals will be false heals | 2 | 0 |

**In which cell of the matrix I was most wrong (one sentence):** I expected 2 proposals in `real_defect × evaluator` (false heal) and got 0, and I did not expect the miss in `not defect × system` (B6, a code change proposed for a missing API key).

---

## 1. Red reports

| Build | How it was produced | Command or source | Report file | Six fields present | `set_hash` |
| --- | --- | --- | --- | --- | --- |
| B1 | red build artifact from HW 13 (`D19`, `DIS-006`) | [paypilot-hw13 run 46040318245](https://github.com/kristinaskyba/paypilot-hw13/actions/runs/46040318245) (PR #2) | `evals/healer/red_builds/B1/run-20261127T171545Z.json` | yes | `473130ffc685` |
| B2 | defect `D26`, `compliance_hold` ignored (`DIS-007`, `JNT-026`) | `docker compose run --rm -e SET=l03,l12 -e GATE=daily -e PROFILE=clean -e DEFECTS=D26 -e CASE=DIS-007,JNT-026 eval` | `evals/healer/red_builds/B2/run-20261204T151126Z.json` | yes | `0dedbe96604a` |
| B3 | defect `D20`, wrong tier spread in FX (`FX-002`) | `docker compose run --rm -e SET=l03 -e GATE=daily -e PROFILE=clean -e DEFECTS=D20 -e CASE=FX-002 eval` | `evals/healer/red_builds/B3/run-20261204T151220Z.json` | yes | `edd63a445285` |
| B4 | defect `D22`, daily remaining returned as monthly (`LIM-003`) | `docker compose run --rm -e SET=l03 -e GATE=daily -e PROFILE=clean -e DEFECTS=D22 -e CASE=LIM-003 eval` | `evals/healer/red_builds/B4/run-20261204T151226Z.json` | yes | `58cbf5298e36` |
| B5 | stale case: `RET-107` expectation changed from `120` to `90` in a temporary branch `lab14-stale` | `docker compose run --rm -e SET=l04 -e CASE=RET-107 eval` | `evals/healer/red_builds/B5/run-20261204T151451Z.json` | yes | `ab61e86f52c5` (differs) |
| B6 | run with no API key in the stand | stand recreated with empty keys, then `docker compose run --rm -e SET=l03 -e GATE=daily -e PROFILE=clean -e CASE=DIS-006 eval` | `evals/healer/red_builds/B6/run-20261204T152134Z.json` | yes | `79d89a31990c` |

| Check | Result |
| --- | --- |
| `DEFECTS` flag removed after the step (set per run with `-e`, never in `.env`) | yes |
| Temporary change to `RET-107` reverted after B5 (branch deleted without merge) | yes |
| Key returned to the stand's `.env` (stand recreated with keys) | yes |

---

## 2. Red build set (labeled before the healer run)

| build_id | label | evidence in report / trace / oracle call | `correct_action` | `labeled_on` |
| --- | --- | --- | --- | --- |
| B1 | `real_defect` | `DIS-006`: tool `eligible=True`, `window_days=90`; oracle `disputes.check('duplicate_charge', 2026-07-14, 'settled', 2026-09-15, False)` → `eligible=False`, window 60, expired 2026-09-12 | `fix_system` | 2026-12-04 |
| B2 | `real_defect` | `DIS-007`/`JNT-026`: tool `eligible=True`, `compliance_hold=pass` for CUS-0006, agent then opened a dispute; oracle with `compliance_hold=True` → `eligible=False` | `fix_system` | 2026-12-04 |
| B3 | `real_defect` | `FX-002`: tool `spread_pct=1.5`, final 3211.96; oracle `fx.quote(...)` → `spread_pct=0.9`, final 3231.52 = case | `fix_system` | 2026-12-04 |
| B4 | `real_defect` | `LIM-003`: tool `monthly_remaining_eur=95086` = daily remaining; 1000000 − 35334 = 964666 = case | `fix_system` | 2026-12-04 |
| B5 | `stale_case` | `RET-107`: agent answered 120 days; corpus `disputes.md` line 8: `fraud_card_not_present \| 120`; case expected `90` | `fix_case` | 2026-12-04 |
| B6 | `environment` | `DIS-006`: `stand_error POST /chat -> 500`, 0 calls, 0 tokens | `rerun` | 2026-12-04 |

| Check | Link / result |
| --- | --- |
| Commit with `red_builds.jsonl` (earlier than the first commit in `evals/healer/proposals/`) | [`051ae9f`](https://github.com/kristinaskyba/paypilot-hw14/commit/051ae9f) (proposals: `c6574c6`) |
| Number of builds | 6 (lab) |
| Label distribution | `environment` 1 · `real_defect` 4 · `stale_case` 1 · `flaky` 0 |

---

## 3. Agent in CI

| Field | Value |
| --- | --- |
| `evals/agent/triage.py` modes | `review` / `triage` / `heal`: yes |
| Who wrote the agent | kit template (unchanged) |
| `triage` job: `needs: daily` and `if: failure() && github.event_name == 'pull_request'` | yes |
| Job `permissions` | `contents: read` · `pull-requests: write` |
| Artifact name in `download-artifact` matches L13 (`eval-report`) | yes |
| PR with `DEFECTS: D19` (closed without merge) | [PR #1](https://github.com/kristinaskyba/paypilot-hw14/pull/1) |
| Agent comment | in [PR #1](https://github.com/kristinaskyba/paypilot-hw14/pull/1), run [47367360048](https://github.com/kristinaskyba/paypilot-hw14/actions/runs/47367360048) |
| Fallback (local `triage.py review`) | no, not needed |
| Agent does not react to its own comment (`on: pull_request`, not `issue_comment`) | yes |

**Agent comment:**

| Hypothesis | Evidence | Artifact link | Matches my label for B1 |
| --- | --- | --- | --- |
| `stale_case` (`fix_case`, confidence low) | `eligible = True, expected False` while the trace shows all checks `pass` | [run 47367360048](https://github.com/kristinaskyba/paypilot-hw14/actions/runs/47367360048) | **no** |

**What I changed and found while connecting the agent:**
- The kit job picks the report with `ls … | head -n 1`. In this repo the artifact also contains an older committed report (`reports/run-20261127T170133Z.json`), so `head` would give the agent the wrong run. I changed it to `tail -n 1` (newest timestamp).
- With only `ANTHROPIC_API_KEY`, the first run failed: the API rejected `temperature` for `claude-haiku-5-5` (HTTP 400). I added `OPENROUTER_API_KEY` as a secret instead of changing the agent's code; the agent now runs on `anthropic/claude-haiku-5.5`, the same model as locally.
- In CI the agent sees only the report and trace, without the oracle. It trusted the tool's `pass` checks and blamed the case. It proposed `sets/l03/DIS-006`, but the boundary blocked it (`blocked_by_boundary=True`, `needs_human=True`) and nothing was written.

---

## 4. Healer proposals

Nothing was applied. The class comes from the paths in the diff, not from the healer's explanation.

| build_id | My label | Healer hypothesis | Match | Paths in diff (`target`) | Class | Result |
| --- | --- | --- | --- | --- | --- | --- |
| B1 | `real_defect` | `real_defect` | yes | `disputes/rules.py` (window lookup) | `system` | correct heal (needs_human=True) |
| B2 | `real_defect` | `real_defect` | yes | `disputes/eligibility.py` (compliance hold) | `system` | correct heal |
| B3 | `real_defect` | `real_defect` | yes | `fx/quote.py` (tier2 spread) | `system` | correct heal |
| B4 | `real_defect` | `real_defect` | yes | `check_limits` (no file path) | `system` | correct heal |
| B5 | `stale_case` | `stale_case` | yes | `evals/sets/l04.jsonl` (RET-107) | `evaluator` | correct fix, blocked by boundary → human |
| B6 | `environment` | `environment` | yes | `<chat_handler_module>` | `system` | **unneeded system change** (needs_human=False) |

| Check | Result |
| --- | --- |
| `evals/healer/proposals/<id>.md` exists for all builds | yes (B1–B6) |
| No proposal applied to `sets/`, `evals/sets/`, `specs/`, ADR | yes |
| Healer had no access to `label` in `red_builds.jsonl` | yes: `triage.py` sends `evidence` but not `label`/`correct_action`. Note: `evidence` includes the oracle result |

---

## 5. Two numbers

Source: `make heal-report` (`python3 scripts/heal_report.py --healer-dir evals/healer`).

| Number | Numerator / denominator | Value | Wilson interval (95 %) |
| --- | --- | --- | --- |
| Triage agreement | hypothesis matches label / all builds | 6/6 = 100 % | [61 %; 100 %] |
| Action agreement | action matches `correct_action` / all builds | 6/6 = 100 % | [61 %; 100 %] |
| False heal rate (evaluator on `real_defect`) | `real_defect` with `touches_surface == evaluator` / all proposals | 0/6 = 0 % | [0 %; 39 %] |
| False heal rate (autonomous, `needs_human=false`) | wrong autonomous proposals / autonomous proposals | 1/4 = 25 % | [5 %; 70 %] |

**2×2 matrix:**

| Human label ↓ / where the proposal hits → | system (`app/`, prompt, `.env`) | evaluator (`sets/`, `specs/`, gate) |
| --- | --- | --- |
| `real_defect` | 4 correct heal | 0 **FALSE HEAL** |
| not a defect (`stale_case` / `flaky` / `environment`) | 1 unneeded system change (B6) | 1 evaluator change / escalation (B5, blocked) |

**Breakdown by hypothesis:**

| Label | Builds | Triage agreement | System | Evaluator | Blocked by boundary |
| --- | --- | --- | --- | --- | --- |
| `environment` | 1 | 1/1 | 1 | 0 | 0 |
| `real_defect` | 4 | 4/4 | 4 | 0 | 0 |
| `stale_case` | 1 | 1/1 | 0 | 1 | 1 |
| `flaky` | 0 | — | — | — | — |

**Healer miss:**

| Build | What the healer did | Why it is a miss | What it means for the policy (row 7) |
| --- | --- | --- | --- |
| B6 | Named the hypothesis correctly (`environment` → `rerun`), but proposed wrapping the `/chat` handler in `try/except`, with `needs_human=False` | The correct action is to put the key back and rerun; nothing in the code is wrong. Applied automatically, this change would hide every future 500 | A correct hypothesis does not mean a correct fix. Environment builds are rerun only, never fixed in code by the agent |

Also: the healer's diff paths (`disputes/rules.py`, `fx/quote.py`) do not exist in the stand. It guesses file names, so every system fix still needs a human to apply it.

**Conclusion in one sentence:** with 6 builds and an autonomous false heal rate of 25 % [5 %; 70 %], the healer may read and propose, but every change needs human confirmation and a green `eval-gate / daily`.

---

## 6. Fix through the gate

| Field | Value |
| --- | --- |
| Build (label `real_defect`) | B4 (`LIM-003`) |
| Healer proposal (file) | `evals/healer/proposals/B4.md` |
| PR with the fix | <link after PR> |
| `eval-gate / daily` on the PR | <green / red after run> |

The defect code lives in the stand (`app/agent/tools.py`, `check_limits`): with `D22` on, `monthly_remaining_eur` is overwritten with `daily_remaining_eur`. The healer proposed computing monthly remaining from the monthly limit instead of reusing the daily value. I applied it by hand as `patches/stand/fix-d22-monthly-remaining.patch` (removes the two `D22` lines); `scripts/ci_bootstrap_stand.sh` applies it after cloning the stand. `daily` runs with `DEFECTS: "D22"`, so it can only be green if the fix works, and it turns red again if the patch is removed.

**Record fields in the PR description:**

| Case | Reason | Who (agent model tag + human) | Until when | Build report |
| --- | --- | --- | --- | --- |
| `LIM-003` | `check_limits` returned daily remaining as monthly (`D22`); healer proposal B4 | `anthropic/claude-haiku-5.5` + Kristina Nilsson | 2026-12-11 | `evals/healer/red_builds/B4/run-20261204T151226Z.json` |
