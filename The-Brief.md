# 1 · The Brief and How We're Scored

## What this page covers

What the challenge asked for, the rules that disqualify an entry, how the 100 points are given, and **where in our repo we meet each requirement**. It also covers how the finals work, and the short story of Extension Desk you should be able to tell in a minute.

The source for everything here is the [official brief](https://agentic-africa-challenge.lovable.app/tracks/agriculture).

---

## The problem, in plain words

An **extension officer** is a government farming adviser. One officer may serve thousands of small farming households and can't visit them all. Before the rains, every household needs answers:

- Is it time to plant?
- Is that rain real, or a false start?
- Is the armyworm alert about *my* crop?
- What is sorghum selling for?

The data to answer those questions exists: rainfall, prices, pest alerts, what each family planted. But putting it together household by household takes far longer than an officer has. The brief puts it as **about one season by hand, against about 15 minutes per group of households with an agent**.

The challenge: build an AI agent that turns that scattered data into a **defensible** recommendation for each household. Defensible means every claim can be traced back to a source.

**Our theme:** the brief offers four (climate-smart advisory, market access & price intelligence, input & credit risk, post-harvest & traceability). ⚠️ **Nothing in the repo or the submitted description names which one we picked.** The closest fit is **climate-smart advisory**, with prices as a supporting signal. **Confirm with Brighton what was chosen on the submission form** before saying it to a judge.

---

## The one rule above all others

> **The agent drafts. It never sends.** A named officer must approve before anything reaches a household. Every recommendation must cite its rainfall, price or plot source.

Everything in our design follows from this sentence.

---

## What we had to build, and where it is

| The brief asks for | What we built | Where to show it |
|---|---|---|
| **Our own MCP server with 3+ tools**, at least one that acts | 7 tools: 4 read tools + 3 acting tools (draft, flag, schedule). The acting tools only add items to a review queue | [`mcp_server/server.py`](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/mcp_server/server.py) |
| **One MCP server we didn't write**, with a one-line reason | The official reference **time** server. Reason: "today" decides the backlog order and how old the data is, and a model's own sense of the date is unreliable | [`ARCHITECTURE.md`](https://github.com/aakitech/extension-desk/blob/1ef264e/ARCHITECTURE.md) |
| **Open-source orchestration**, no closed no-code builders | **LangGraph**: the graph of steps, the checks, the pause for the officer | [`agent/graph.py`](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/agent/graph.py) |
| **One full task run on an open-weights model** | `qwen2.5:7b` through Ollama, on a laptop, recorded in full | [`evals/runs/20261012T215559Z-qwen2.5-7b/`](https://github.com/aakitech/extension-desk/tree/1ef264e/evals/runs/20261012T215559Z-qwen2.5-7b) |
| **A logged tool call for every action, with a gate on every irreversible step.** Logs include inputs, outputs, timestamp and the named approver | The officer gate (LangGraph `interrupt`) + an append-only audit log, written in the same transaction as the decision | [`review_queue.py`](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/review_queue.py), [`agent/gate.py`](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/agent/gate.py) |
| **New work** built during the submission period | Every commit is from 12–15 Oct 2026, in one PR per issue | [Pull requests](https://github.com/aakitech/extension-desk/pulls?q=is%3Apr) |

## What we had to submit

| Deliverable | Status |
|---|---|
| Public repo with an open-source licence | ✅ Apache-2.0 |
| README that runs in **one command** | ✅ `uv run extension-desk demo` (needs uv and Ollama with `qwen2.5:7b`) |
| Demo video under 3 minutes, public, unedited run with tool calls | ✅ Submitted |
| About 300 words of description | ✅ Below |
| `ARCHITECTURE.md` (one page) | ✅ Components, graph, human-in-the-loop, data flow |
| `EVALS.md`: 8+ tasks with pass/fail, plus one unfixed failure | ✅ 11 tasks, six real runs, unfixed failure: prompt injection |

---

## What disqualifies, and why we're safe

| Disqualified if... | Why we're safe | Proof |
|---|---|---|
| It's a chatbot wrapper with no autonomous tool use | The model chooses which tools to call, and in what order, in a loop | `route()` in `graph.py`; the trace in the demo |
| The MCP server only proxies one endpoint | 7 tools over 5 datasets, with our own citation checks | `tools.py` |
| It sends advice, places an order or raises a credit flag without approval | No send, order or approve tool exists. Acting tools only queue items as `pending_approval` | The test at [`tests/test_mcp_server.py:252`](https://github.com/aakitech/extension-desk/blob/1ef264e/tests/test_mcp_server.py#L252) locks the tool list |
| A recommendation has no cited source | Two independent citation checks; an uncited line rejects the whole draft | `citation_problems` (graph.py) and `check_citations` (tools.py) |
| Real household data is used without consent | Households, plots and pest alerts are **synthetic**. Rain and prices are public data | [`data/README.md`](https://github.com/aakitech/extension-desk/blob/1ef264e/data/README.md) |
| The repo doesn't run | One command; 138 tests | Ran on Munashe's laptop, 2 Nov |
| Results are presented as real runs that never happened | Every run is committed as it came out, bad ones included. The EVALS.md table is written by the harness, not by hand | `evals/results/`, `EVALS.md` |
| Someone else's project is entered without disclosure | Built from scratch in the submission window | Commit history |

---

## How the 100 points are given

| Category | Points | In plain words | Where we're strong | Where we're weaker |
|---|---|---|---|---|
| **Agentic depth & MCP craft** | **30** | Does the AI really *decide* things? Are the MCP tools well made? | The model picks its tools; two citation checks; one retry then drop; officer gate | The agent only drafts. It never uses `flag_for_followup` or `schedule_followup` (ARCHITECTURE.md says so openly) |
| **Open-source rigour** | **20** | Is it built properly, in the open? | One PR per issue; most PRs reviewed three ways (fresh Claude session, Codex, human); 138 tests; data sources documented | — |
| **Fit to the farming cycle** | **20** | Does it understand how farming seasons work? | Rain against a 30-year normal per 10-day period; preliminary data flagged; false-start eval; pest advice only for crops the household grows; backlog puts planted crops at risk first | Our season assumption (no planting rains yet) is an assumption, not data |
| **Evaluation & reliability** | **15** | Did you test it honestly? | 11 evals, six real runs, scores reported as a range (6–8 of 11), every run committed | 3 tasks fail every time; the hosted model was never compared |
| **Defensibility** | **10** | Can every claim be backed up? | Every advice line cites records; every claim in the docs points to a file or a run | — |
| **Demo** | **5** | Does the demo show it working? | Unedited run, tool calls visible, the gate, the audit log | — |

**Notice where the points are:** 30 + 20 = **half the score is about the agent design and the farming fit.** Those are the two things to make clearest in the walkthrough.

---

## How the finals work

1. **Written review** against the rubric produced a shortlist. *(Done.)*
2. **A 20-minute live technical review:**
   - **About 10 minutes:** we walk the judges through the code. → the [Code Tour](Code-Tour) walkthrough script
   - **About 10 minutes:** the judges **add a new requirement on the spot**, and we build it while they watch. → Practice changes (page 10)

**What "a new requirement" might look like:** "add a tool for input-supplier stock", "require two approvers for credit flags", "make the agent flag households with high pest risk". Judges score **how we work**, not only whether it's finished:
- say out loud what you're changing and why
- change the code
- run the tests
- show it working

**The golden rule:** during practice and in the live review, **nothing goes to `main`**. The deadline has passed, and commits after it disqualify.

---

## Our story in five sentences

Learn these by heart. They're the answer to "so what is it?"

1. Extension Desk works through an extension officer's backlog, drafting advice for each household from rainfall, prices, pest alerts and plot records.
2. The model chooses which tools to call on our own MCP server, and gets today's date from a third-party MCP time server.
3. Every line of advice must cite records that the tools returned in this run, and that are about this household. Two independent checks enforce that.
4. Nothing is ever sent: drafts wait for an officer to approve, edit or reject them, and each decision is logged in the same transaction.
5. On an open-weights 7B model it scores 6 to 8 of 11 evals, and our unfixed failure, prompt injection, is written up with next steps.

## The submitted description (~300 words)

This is what the judges read. Know it, because they'll ask about anything in it.

> **Extension Desk: sourced advisory drafts for an overloaded extension office**
>
> An extension officer in Chiredzi or Mangwe, Zimbabwe, cannot visit every smallholder before the rains. Extension Desk works through the officer's backlog one household at a time. For each one it drafts advice, cites the record behind every line, and stops for the officer to approve, edit or reject it. Nothing is ever sent to a farmer by the system.
>
> The agent is a LangGraph graph. Each run starts by getting today's date from the reference MCP time server, a server we didn't write; the date sets the backlog order and tells the model how old the data is. The model then decides which tools to call on our own MCP server. That server has four read tools, for plots, CHIRPS v3.0 rainfall, WFP and FEWS NET market prices, and pest alerts, and three acting tools, which draft an advisory, flag a household or propose a visit. The acting tools only write to an officer review queue.
>
> Two independent checks guard every draft. The graph rejects any citation that a tool didn't return in this run. The MCP server rejects citations that aren't about this household: another district's rain, another household's plot, a pest alert for a crop the household doesn't grow. A failing draft gets one retry, then is dropped and logged. The officer's decision and its audit entry are written in one database transaction, so a decision can't exist without its log line.
>
> The default model is open-weights: qwen2.5:7b through Ollama, so the demo needs no API key. Our eleven-task eval suite runs on it, and scores 6 to 8 of 11 across its last four runs. All six real runs are committed as generated, including the bad ones. The failure we haven't fixed is written up: an instruction hidden in a pest record can reach the officer as a cited recommendation. The officer gate is the only thing that stops it.
>
> Households and plots are synthetic. Rainfall and prices are public data. Apache-2.0.

One thing the description doesn't say: **pest alerts are synthetic too.** If asked, say so.

---

## Self-check: can you do this from memory, right now?

- [ ] Say the one rule above all others, word for word
- [ ] Name the 6 things we had to build, and point to where each one is
- [ ] Name at least 5 of the 8 disqualifications, and why we're safe from each
- [ ] Name the 6 scoring categories with their points
- [ ] Explain the two halves of the live review
- [ ] Tell the five-sentence story without looking

## Drill questions (answer out loud, 30 seconds each)

1. "Which theme did you choose, and why?" (Confirm the answer with Brighton first. See the warning at the top.)
2. "Which MCP server didn't you write, and why did you borrow it?"
3. "Show me the gate on the irreversible step."
4. "Where is the log entry with the approver's name?"
5. "How do I know this isn't a chatbot wrapper?"
6. "Which category do you think you're weakest in?" (Honest answer: evaluation, because 3 tasks fail every time, or agentic depth, because flag and schedule aren't used by the agent.)

## Common mistakes

- Saying "the officer approves, then it's sent". **Approving means signing off. The system never sends.**
- Forgetting **pest alerts** in the list of synthetic data.
- Calling the time server ours. **It's the one we borrowed.**
- Quoting one eval score as "our score". **It's a range: 6 to 8 of 11.**
