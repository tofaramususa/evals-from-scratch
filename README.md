# evals-from-scratch

Learning the fundamentals of RL environments, baselining and benchmarking for coding agents by rebuilding each piece myself, in public, using public formats ([Harbor](https://github.com/laude-institute/harbor) / Terminal-Bench) and tasks I wrote.

Companion project: [taskaudit](https://github.com/tofaramususa/taskaudit), a pre-ship auditor for coding-agent tasks.

## Stages

| Folder | Week | What I build | Done when |
|---|---|---|---|
| `00-setup` | 0 | Harbor installed, one Terminal-Bench task run with the oracle and do-nothing agents | I can explain every file in a task and when it runs |
| `01-tasks` | 1 | 4 original tasks, each with one trap: rounding, tie-breaking, a security fix, mutation testing | Oracle scores 1, do-nothing scores 0, `taskaudit check` passes |
| `02-harness` | 2 | `harness run <task> --agent ...`: build, run agent, copy tests in after, verify, read reward | Same results as Harbor on 9 tasks |
| `03-baselines` | 3 | Agent runs (mini-swe-agent), human blind-solve baseline, pass@k with confidence intervals | Report with intervals, cost and tokens |
| `04-benchmark` | 4 | `calibrate`: difficulty bands from a model panel, failure taxonomy, leaderboard | One task moved between bands on purpose |
| `04b-open-ended-eval` | 4 | A "review this pull request" eval: rubric, model grader, agreement with my own grades | I can say how far to trust the grader |
| `05-validity` | 5 | taskaudit extended by me: robustness (false negatives), proxy-check rule | Walkthrough done, features merged |
| `writeups` | all | A 1–2 page note per stage: question, setup, results, surprises, next | One per stage |

Full plan: [PLAN.md](PLAN.md). Week 6 is the capstone: auditing 20–30 public Terminal-Bench tasks with taskaudit and publishing the findings.

## Rules

- I write the code. Every task here is my own; nothing comes from any employer's or client's tasks, tooling or guidelines.
- Each stage ends with a write-up in `writeups/`.
