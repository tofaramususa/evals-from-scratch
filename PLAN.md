# Evals from scratch: the plan

Started Dec 14, 2026

## Goal

In 6.5 weeks, rebuild the eval stack myself and use it, so every line of my CV's Mercor section is backed by public code I wrote, plus one public finding about a real benchmark.

| Repo | Role |
| --- | --- |
| `evals-from-scratch` (this repo) | Learning repo: tasks, harness, agents, baselines, benchmark, open-ended eval. One folder per stage. |
| [`taskaudit`](https://github.com/tofaramususa/taskaudit) | Impact project: task validity auditor. I take ownership of it in week 5 and extend it myself. |

- **Time:** 8 to 10 hours a week, alongside my job.
- **Cost:** weeks 0 to 2 are free. Weeks 3 and 4 need a model API key, about $15 to $65 in total with cheap models.
- **Out of scope for now:** training models, RL training runs, the ML fundamentals track. Those are the next project.

## At a glance

| Phase | Stages |
| --- | --- |
| Build the stack | Week 0: Setup · Week 1: Tasks · Week 2: Harness |
| Measure models | Week 3: Baselines · Week 4A: Calibration · Week 4B: Open-ended eval |
| Validity and impact | Week 5: taskaudit · Week 6: Capstone (Terminal-Bench audit) |

Each stage builds on the one before it and ends with a short write-up. The week 6 audit is the public result.

## Week by week

### Week 0: Setup (half a day)

- **Build:** the repo with a folder per stage, uv and Docker. Install Harbor, run one public Terminal-Bench task with the reference-solution and do-nothing agents, read its files.
- **Done when:** I can explain each file in a Harbor task and when it runs.

### Week 1: Tasks and verifiers

- **Concepts:** how a task is built, how the instruction (spec) differs from the tests, why tests stay hidden, determinism, underspecified tasks, hints that give the answer away, the verifier is the reward.
- **Read:** 3 Terminal-Bench tasks (easy, medium, hard) and the task-validity part of the Agentic Benchmark Checklist.
- **Build:** 4 original tasks, each with one built-in trap: bug fix (rounding, half-even vs half-up), feature build (tie-breaking order), security review (path traversal or injection, fix verified by tests), mutation testing (the agent writes tests that must catch my planted bugs).
- **Done when:** each reference solution scores 1 and each do-nothing run scores 0 in Harbor, and `taskaudit check` passes.
- **Write-up:** What makes a task hard but fair.

### Week 2: Harness

- **Concepts:** container isolation, why tests are copied in only after the agent finishes, timeouts, network access, image caching, reproducibility.
- **Build:** `harness run <task> --agent oracle|nop|<cmd>`: build the image, start the container, run the agent, copy in the tests, run the verifier with a timeout, read the reward, save logs and a result JSON. Then run tasks in parallel.
- **Done when:** it gives the same results as Harbor on my 4 tasks and 5 Terminal-Bench tasks.
- **Write-up:** What a harness has to get right.

### Week 3: Agents and baselining

- **Concepts:** how an agent loop uses a container, typical failures (loops, timeouts, cheating), why one run means nothing, the unbiased pass@k estimator, confidence intervals, cost per solve.
- **Read:** mini-swe-agent's source, the pass@k section of the Codex paper, Anthropic's Adding error bars to evals.
- **Build:** connect the harness to mini-swe-agent. Human baseline: blind-solve 2 unseen public tasks, timed, with notes. Model baseline: 3 to 4 models, 5 runs per task, saved to SQLite or JSONL. Report pass@1 and pass@k with intervals, cost and tokens.
- **Write-up:** Baselining: humans vs models on 4 tasks.

### Week 4: Benchmarking, calibration and one open-ended eval (1.5 weeks)

- **Part A, calibration:** `calibrate` assigns each task a difficulty band from the panel's pass rates and flags tasks outside the target band. Group failures from transcripts. Leaderboard with confidence intervals. One calibration loop: change a task and show its band move. Read the Terminal-Bench paper and OpenAI's SWE-bench Verified write-up.
- **Part B, open-ended eval (2 to 3 days):** a "review this pull request" task with 2 to 3 real problems (one subtle) and some distractions. A weighted rubric of 6 to 10 criteria. A model grader. I grade about 20 reviews myself, then measure agreement with the grader (Cohen's kappa), find its biases (length, own-style, order) and try to game it. Read Judging LLM-as-a-Judge (Zheng et al., 2023) and OpenAI's HealthBench write-up.
- **Done when:** I can say how far to trust the grader, where it fails, and what I changed in the rubric because of it.
- **Write-ups:** Calibrating difficulty: what moved the needle. Grading open-ended work: how far can you trust a model grader?

### Week 5: Validity, and taking ownership of taskaudit

- **Concepts:** false positives (wrong code passes), false negatives (right code fails), proxy checks, leaks, mutation testing, equivalent mutants.
- **Read:** UTBoost, BenchJack, the rest of the Agentic Benchmark Checklist.
- **Build (I write it):** a walkthrough of the existing code until I can explain every design choice. `robustness`: correct but different solutions the grader should accept, plus repeated reference runs to catch flaky rewards. A static rule that flags proxy checks. `calibrate` from week 4 as an optional taskaudit command.
- **Decide:** keep taskaudit standalone, or contribute `strength` and `robustness` upstream to Harbor (which now ships `harbor lint` and `harbor check`).

### Week 6: Capstone, the public result

- Run taskaudit on 20 to 30 public Terminal-Bench tasks.
- Sort findings by hand into real problems vs false alarms, and tune the checks.
- Publish the report Auditing N Terminal-Bench tasks, with real weak tests and leaks shown as diffs.
- Open upstream pull requests for the real problems.
- Update the CV and LinkedIn projects section, pin both repos.

## Evidence at the end

| CV claim | Public evidence | Week |
| --- | --- | --- |
| Containerized tasks, hidden tests, reference solutions | 4 original tasks | 1 |
| Calibrated against a frontier-model panel | Baselines and a calibration loop | 3, 4 |
| Fixed checker false negatives, replaced proxy checks | `robustness` and the proxy-check rule in taskaudit | 5 |
| Removed answer leaks, mutation testing | taskaudit static checks and `strength`, owned and explained | 5 |
| Constraints that expose systematic model failures | Rounding, tie-breaking and concurrency traps, plus the failure taxonomy | 1, 4 |
| Blind-solved baselines, graded coding agents | Human baseline and transcript grading | 3 |
| Rubrics, benchmark design | Pull-request review eval with a checked model grader | 4 |

Also: 6 short write-ups, a public audit report, and upstream pull requests where I find real problems.

## Ground rules

- **I write the code.** Claude explains, points to sources, reviews and asks the questions an interviewer would. Claude writes scaffolding only when I ask.
- **Original work only:** public formats (Harbor, Terminal-Bench, SWE-bench) and my own tasks. Nothing from any employer's or client's tasks, tooling, guidelines or clients.
- **Commits:** a Claude co-author line only where Claude wrote the code.
- **Each stage ends with a 1 to 2 page write-up:** question, setup, results, what surprised me, what's next.
- **Tests:** run only the test files for the code I changed.

## Progress

- [ ] Week 0: setup, first Harbor run, explain every task file
- [ ] Week 1: 4 tasks pass oracle and nop, write-up
- [ ] Week 2: harness matches Harbor on 9 tasks, write-up
- [ ] Week 3: human and model baselines, write-up
- [ ] Week 4A: calibration loop, write-up
- [ ] Week 4B: open-ended eval and grader study, write-up
- [ ] Week 5: taskaudit walkthrough, robustness, proxy-check rule
- [ ] Week 6: Terminal-Bench audit report, upstream pull requests, CV update
