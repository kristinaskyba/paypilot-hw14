# Self-Healing Policy — PayPilot

### SELF-HEALING POLICY · PayPilot · v1 · 2026-12-04

**Author:** Kristina Nilsson (QA responsible for evals)

| # | Row | Rule |
| --- | --- | --- |
| 1 | Mandate | **Ship it**: release speed matters more than small mistakes, but no change bypasses the gate or touches protected artifacts. |
| 2 | Agent | `evals/agent/triage.py` · model `anthropic/claude-haiku-5.5` (OpenRouter), checked 2026-12-04 · runs only after a red `daily` on a PR. |
| 3 | Autonomous (Read / Compute) | Job `triage` (`contents: read`, `pull-requests: write`) reads the `eval-report` artifact and posts one PR comment with hypothesis, evidence and artifact link. `heal` writes a proposal file and applies nothing. |
| 4 | With confirmation (reversible Write) | Empty for auto-PRs: autonomous false heal rate is `25% [5%; 70%]`. A human takes a checked diff from `evals/healer/proposals/`, opens a PR with the 5 record fields (case · reason · who · until when · build report), and the PR must pass `eval-gate / daily`. |
| 5 | Never (irreversible Write) | `sets/`, `evals/sets/`, `specs/`, `docs/adr/`, this policy; `tolerance` / `runs` / `gate` / thresholds; anything in the `release` layer; merging or bypassing the gate; code changes for `environment` builds. |
| 6 | Measured | N = 6 labeled red builds (`red_builds.jsonl` committed before `proposals/`): triage agreement `6/6 = 100% [61%; 100%]`, evaluator false heal `0/6 = 0% [0%; 39%]`, autonomous false heal `1/4 = 25% [5%; 70%]`. |
| 7 | Where it does not work | Proposes code changes for environment failures with `needs_human=false` (B6). Without the oracle in its context it trusts the tool and blames the case (CI comment on PR #1). Its diff paths are guessed and do not exist. |
| 8 | What we traded | A first diagnosis of a red PR in seconds ↔ no autonomous write to the repository and no agent action in `release`. |
| 9 | What we do not do | No softer `eval-gate` for agent PRs; no "rerun `flaky` until green" (`flaky` always goes to `move_layer`). |
| 10 | When we review it | Agent model tag changes · `prompt_version` changes · upper bound of autonomous false heal ≤ 10 % · N ≥ 30 · first incident caused by an agent change. |

### Mandate row

**Current mandate:** Ship it. Under **Zero regulatory risk**, row 4 stays empty for every dispute, compliance and limit case regardless of sample size. Under **Cut the cost**, the agent also flags budget regressions, but its write rights do not change.

### Version history

| Version | What changed | Status | Why |
| --- | --- | --- | --- |
| v0 | "The agent may fix red builds" — no "never" row, no measured interval (the scene from the lesson hook) | superseded by v1 | Nothing stopped the agent from changing a test to make a build green |
| v1 | Added the "never" row (`sets/`, specs, ADR, gate), the L07 scale, numbers with Wilson intervals | accepted | Confirmed by `heal_report.py` on 2026-12-04 |
