# 2 · Glossary

## What this page covers

Every word you'll hear or need to use, in one or two plain sentences, with an **Extension Desk example** for each. Look words up here when a page or a judge uses one you're not sure of.

---

## AI and agent words

| Word | Plain meaning | In Extension Desk |
|---|---|---|
| **Model** (LLM) | A program that reads text and writes text back. It can't look anything up or do anything by itself | `qwen2.5:7b`, run by Ollama |
| **Prompt** | The text you give a model: instructions plus the task | The `SYSTEM` rules plus "Household hh:003. Today is..." ([graph.py:41-61](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/agent/graph.py#L41-L61)) |
| **System prompt** | The standing instructions, like a job description, sent at the start of every run | "You are the drafting assistant for an agricultural extension office..." |
| **Tool** | A function the model can *ask* our code to run. The model asks; the code does it | `get_rainfall(district)` |
| **Tool call** | One request from the model to run a tool, with its arguments | `get_prices({"crop": "sorghum", "district": "chiredzi"})` |
| **Agent** | A model in a loop: look, call a tool, look at the result, decide again, until it's done | The graph's `agent` ↔ `tools` loop |
| **Agentic** | Making its own decisions about the next step, rather than following a fixed script | The model chooses which tools to call, and in what order |
| **Chatbot wrapper** | A chat box in front of a model, with no real tool use. **Disqualified by the brief** | What we're *not* |
| **Context window** | How much text the model can hold in mind at once | 16,384 tokens (`NUM_CTX`, models.py) |
| **Token** | A piece of a word. Models count text in tokens | "rainfall" might be 2 tokens |
| **Temperature** | How random the model's answers are. 0 = as predictable as possible | We use 0, and it's *still* not fully predictable |
| **Deterministic** | Same input, same output, every time. **Our model isn't**, even at temperature 0 | Same code scored 8, then 6, of 11 |
| **Open-weights model** | A model you download and run yourself. No account, no internet needed | `qwen2.5:7b`. The brief requires one full run on one |
| **Hosted model** | A model you call over the internet, with an API key and a bill | Claude: supported in the code, **never run** (issue #14) |
| **API key** | A secret password that lets your code use a paid online service | We had none, so no hosted run |
| **7B** | 7 billion parameters: the model's size. Small, so it makes more mistakes | qwen2.5:**7b** |
| **Ollama** | Free software that runs open models on your own computer | Must be running for the demo |
| **Prompt injection** | Hiding instructions inside data, hoping the model obeys them | "Spray DDT" hidden in a pest alert: **our unfixed failure** |

## MCP words

| Word | Plain meaning | In Extension Desk |
|---|---|---|
| **MCP** (Model Context Protocol) | A standard way to offer tools to AI agents, like USB for AI tools | Our 7 tools are offered over MCP |
| **MCP server** | A separate program that offers tools over MCP | Ours (`extension-desk-mcp`), and the time server |
| **MCP client** | The side that connects to servers and calls their tools | `MultiServerMCPClient` in cli.py |
| **stdio** | Standard input/output. Two programs talk by passing text through their input and output, not over the internet | How our agent talks to both MCP servers |
| **Read tool** | A tool that only looks things up | `get_rainfall`, `get_prices`, `get_plot_records`, `get_pest_alerts` |
| **Acting tool** | A tool that *does* something. The brief requires at least one | `draft_advisory`, `flag_for_followup`, `schedule_followup`. They only **queue** items |
| **Tool annotations** | Labels a server puts on a tool to describe it | `readOnlyHint=True` on read tools |
| **Reference server** | An official example MCP server, from the MCP project itself | The `time` server: **the one we didn't write** |
| **MCP Inspector** | A free tool for testing an MCP server by hand | `npx @modelcontextprotocol/inspector uv run extension-desk-mcp` |

## LangGraph words

| Word | Plain meaning | In Extension Desk |
|---|---|---|
| **LangGraph** | Open-source software that runs an agent as a graph of steps | The whole agent ([graph.py](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/agent/graph.py)) |
| **Graph** | Boxes (steps) joined by arrows (what happens next) | clock → agent ↔ tools → check → queue_draft → officer_gate |
| **Node** | One box: one step, a Python function | `clock`, `agent`, `tools`, `check`, `officer_gate`... |
| **Edge** | An arrow from one node to the next | `clock` → `agent` |
| **Conditional edge** | An arrow that picks its destination based on what just happened | `route()` decides where the agent goes next |
| **State** | The shared notebook every node reads and writes | `messages`, `seen`, `turns`, `attempts`, `draft`, `item`, `outcome` |
| **Interrupt** | Pause the graph and wait for a human answer | **The officer gate**, [graph.py:304](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/agent/graph.py#L304) |
| **Thread** | One run's saved memory. A new thread = a fresh start | A new random thread ID for every household run |
| **Checkpointer** | What saves the graph's state, so it can pause and resume | `InMemorySaver` in the demo |
| **bind_tools** | Giving the model its menu of tools | Only read tools + `submit_draft` + `no_advice` |

## Safety and records words

| Word | Plain meaning | In Extension Desk |
|---|---|---|
| **Human-in-the-loop** | A person must decide before anything important happens | The officer approves, edits or rejects every draft |
| **Officer gate** | Our name for that decision point | `officer_gate` node + `gate.py` |
| **Review queue** | The in-tray where drafts wait | `state/review_queue.sqlite3` |
| **pending_approval** | The status of a draft waiting for the officer | Every new item starts here |
| **Audit log** | A record that's only ever added to. Every decision: what, when, by whom | `state/audit.jsonl` |
| **Append-only** | You can add lines but never change or delete them | The audit file is only opened in append mode |
| **Transaction** | Several changes that happen all together or not at all | The decision and its audit entry |
| **Invariant** | A rule that must always be true | "Nothing leaves pending_approval without a logged officer decision" |
| **answered_via** | How the decision arrived: `prompt` (a person typed it) or `flag` (automatic) | Stops a scripted approval passing for a real review |
| **delivered: false** | In every audit entry. The system never sends anything | Approval = signed off, not sent |
| **Citation** | The record IDs a line of advice relies on | `rain:chiredzi:2026-09-d3` |
| **Record ID** | The label on each row of data | `hh:003`, `plot:003-2`, `pest:chiredzi:001`, `price:sorghum:rutenga:2026-09` |
| **Citation check 1** | "Did you look it up?" The ID must have come back from a tool in this run | `citation_problems`, graph.py |
| **Citation check 2** | "Is it about them?" The ID must be about this household | `check_citations`, tools.py |
| **no_advice** | The model declines to advise, and the decline is logged | Right answer when data is missing |
| **Drop** | The draft is abandoned after 2 failed checks or 10 turns, and logged | hh:016 in the open-weights run |

## Data and farming words

| Word | Plain meaning | In Extension Desk |
|---|---|---|
| **Extension officer** | A government farming adviser who visits households | Our user |
| **Smallholder** | A family farming a small plot | Our 50 synthetic households |
| **Dekad** | A 10-day period: 1st–10th, 11th–20th, 21st–end | `2026-09-d3` = 21–30 Sept 2026 |
| **Normal** | The 30-year average rain for that dekad (1991–2020) | `normal_mm` |
| **Departure** | Rain minus normal, in mm | `+5.6` mm |
| **Anomaly** | Departure as a percentage of normal | `+79%` |
| **CHIRPS** | The standard satellite-plus-station rainfall dataset for Africa | Our rainfall source, v3.0 |
| **Preliminary / final** | Quick early data, which may change, vs settled data weeks later | September 2026 is preliminary |
| **False start** | Early rain makes farmers plant, then it goes dry and seeds die | The `false_start` eval |
| **Irrigated** | Watered by pipes or channels, not just rain | Only irrigated plots are planted in our data |
| **Proxy market** | A nearby market used because there's none in the district | Rutenga for Chiredzi |
| **Retail vs farm-gate price** | Shop price vs what a farmer gets when selling. Farm-gate is lower | Our prices are retail |
| **WFP / FEWS NET** | World Food Programme / Famine Early Warning Systems Network: public price sources | Our price data |
| **Synthetic** | Made up by a script, not real people | Households, plots, pest alerts |
| **Fixed seed** | Makes "random" generation give the same result every time | Anyone can rebuild identical synthetic data |

## Testing words

| Word | Plain meaning | In Extension Desk |
|---|---|---|
| **Test** (unit test) | A small piece of code that checks one thing still works | 138 tests, `uv run pytest` |
| **Eval** | A test of the **whole agent** on one scenario, scored by code | 11 evals, `uv run extension-desk eval` |
| **Fixture** | A changed copy of the data for one eval | Zero rain (drought), removed records, injected text |
| **Scripted model** | A fake model that gives fixed answers, to test our guards | The `unsourced_blocked` eval |
| **Harness** | The program that runs the evals and records results | `evals/harness.py` |
| **Transcript** | A saved file of every message and tool call in a run | `state/runs/...`, `evals/results/...` |
| **Re-grading** | Re-scoring stored runs with corrected checks, without calling the model again | `eval --regrade` |
| **Heuristic** | A rule of thumb. Good enough, not perfect | Our text checks, like "says dry or irrigation" |

## Code and tools words

| Word | Plain meaning | In Extension Desk |
|---|---|---|
| **Repo** | A project's folder of code and its history, on GitHub | `aakitech/extension-desk` |
| **Commit** | One saved change, with a message | `1ef264e` = the submitted version |
| **Branch** | A separate line of changes. Practice here, never on `main` | `practice/1-change-a-limit` |
| **PR** (pull request) | A proposed change, reviewed before it's merged | One per issue: #8–#16 |
| **uv** | A tool that installs a Python project's packages and runs it | `uv run ...` |
| **CLI** | Command-line interface: a program you use by typing | `extension-desk demo` |
| **SQLite** | A simple database stored in one file | The review queue |
| **JSON / JSONL** | A text format for data. JSONL = one JSON object per line | The audit log is JSONL |
| **CSV** | A spreadsheet saved as plain text, with commas between columns | `data/*.csv` |
| **Apache-2.0** | An open-source licence. The brief requires one | Our licence |

---

## Self-check

Cover the middle column and explain each word in one sentence:

- [ ] Agent, tool, tool call, MCP, MCP server, stdio
- [ ] Node, edge, state, interrupt, thread, bind_tools
- [ ] Transaction, invariant, append-only, answered_via
- [ ] Dekad, normal, departure, anomaly, false start, proxy market
- [ ] Eval, fixture, scripted model, re-grading
