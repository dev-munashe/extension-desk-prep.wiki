# Extension Desk: Finals Prep Wiki

> Personal study notes by Munashe ([@dev-munashe](https://github.com/dev-munashe)), one of the three team members behind [Extension Desk](https://github.com/aakitech/extension-desk). These are not official project docs: the repo's own README, ARCHITECTURE.md and EVALS.md are the source of truth. Everything here is about the public repo.

---

This is my prep hub for presenting [Extension Desk](https://github.com/aakitech/extension-desk) at the Agentic AI for Africa finals. It has one goal: to be able to walk judges through the code with confidence, answer their questions, and build a new requirement live while they watch.

The format follows the exam-prep wikis I've used before. Every page has at least:

1. **What it covers**, in plain language
2. **A self-check**: can you do this from memory, right now?
3. **Drill questions**: practice answering out loud, the way a judge would ask
4. **Gaps**: anything that came up wrong goes in the [Gaps Log](Gaps-Log)

On top of that, a finished page explains *why* things work the way they do. It has diagrams for anything with a shape, and examples traced step by step with real output.

**Pages marked _(not started)_** exist in the plan but haven't been written yet. That's expected.

---

## The facts that never change

| | |
|---|---|
| **Repo** | [aakitech/extension-desk](https://github.com/aakitech/extension-desk) (public, Apache-2.0) |
| **Submitted commit** | [`1ef264e`](https://github.com/aakitech/extension-desk/commit/1ef264e), 15 Oct 2026, 21:26. **Nothing goes to `main` after the deadline.** Practice happens on local branches only |
| **Track** | Agriculture: "The Extension Backlog" ([brief](https://agentic-africa-challenge.lovable.app/tracks/agriculture)) |
| **Live review** | 20 minutes: about 10 minutes walking judges through the code, then **a new requirement added on the spot** |
| **Team** | Brighton (lead, built most of it) · Munashe (open-weights run, reviews, presenting) · Law (submission, demo) |

### Judging: 100 points

| Category | Points | Where we earn it |
|---|---|---|
| Agentic depth & MCP craft | **30** | The model chooses its own tools; our MCP server has 7 tools; two citation checks; the officer gate |
| Open-source rigour | **20** | One PR per issue, reviews on every PR, 138 tests, data sources documented |
| Fit to the farming cycle | **20** | Rain against normal per 10 days, false-start test, pest alerts only for crops the household grows |
| Evaluation & reliability | **15** | 11 evals, six real runs committed as they came out, one unfixed failure written up honestly |
| Defensibility | **10** | Every claim is backed by a file in the repo |
| Demo | **5** | The video, plus the live run |

---

## Pages

| # | Page | Status | What it gives you |
|---|---|---|---|
| 1 | **[The Brief](The-Brief)** | **Done** | The rules, what disqualifies, the 100 points |
| 2 | **[Glossary](Glossary)** | **Done** | AI words and data words, in one sentence each |
| 3 | **[Code Tour](Code-Tour)** | **Started** | One household, from typing the command to the audit log line. **This is your 10-minute walkthrough** |
| 4 | **[Data Layer](Data-Layer)** | **Done** | The 5 CSV files, real vs made up, the season assumption |
| 5 | **[MCP Server and the 7 Tools](MCP-Server)** | **Done** | Every tool, what it returns, why none can send |
| 6 | **[The Agent Graph](Agent-Graph)** | **Done** | Every box and arrow in the graph |
| 7 | **[Citation Checks](Citation-Checks)** | **Done** | Check 1 (did you look it up?) vs check 2 (is it about them?) |
| 8 | **[Officer Gate and Audit Log](Officer-Gate)** | **Done** | The pause, the decision, the one-transaction rule |
| 9 | **[Evals and the Unfixed Failure](Evals)** | **Done** | The 11 tasks, six runs, the prompt-injection failure |
| 10 | Practice changes 1–5 | _(not started)_ | Step-by-step changes, easy to hard, for the live review |
| 11 | **[Judge Questions](Judge-Questions)** | **Done** | Questions with short, true answers |
| 12 | **[Running It on Your Laptop](Running-It-On-Your-Laptop)** | **Done** | Setup, commands, timings on Munashe's laptop |
| — | **[Gaps Log](Gaps-Log)** | **Live** | Everything that came up wrong or unclear, so review time goes where it's needed |

---

## Progress tracker

Rate yourself honestly after each session. The aim is to be at **"can explain it to a judge"** on every row before travel.

| Area | Heard of it | Can explain it | Can show it in the code | Can change it live |
|---|---|---|---|---|
| The brief and rules | ✅ | | | |
| AI words (agent, tool, MCP, LangGraph, interrupt) | ✅ | ✅ | | |
| Data layer | ✅ | ✅ | | |
| MCP server and tools | ✅ | | | |
| The agent graph | ✅ | | | |
| Citation checks | ✅ | | | |
| Officer gate and audit log | ✅ | | | |
| Evals and the unfixed failure | ✅ | | | |
| Running it | ✅ | ✅ | ✅ | |

## Session log

| Date | What was done |
|---|---|
| 27–29 Oct | Found the team's catch-up deck. Went through slides 1–11 one at a time with check questions. Corrected the deck's acting-tool and file-path details |
| 30 Oct – 1 Nov | Two full passes through the deck, focusing on words and the big picture |
| 2 Nov | Laptop set up: uv, Ollama, `qwen2.5:7b`. **All 138 tests pass. First demo run worked end to end (12.7 min)** |
| 3 Nov | Wiki started: Home, Code Tour, Running It, Gaps Log |
| 4 Nov | Finished round 1 of the Code Tour (about 40–50% understanding). Wrote The Brief and Judge Questions. Next: Code Tour self-check from memory, then practice changes hands-on |
