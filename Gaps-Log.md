# Gaps Log


---

Everything that came up wrong, unclear or missing, so review time goes where it's needed. Add to it after every session. When something is fixed, tick it, but don't delete it.

## My understanding: answers I got wrong or half-right

| Date | Question | What I said | What's right | Fixed? |
|---|---|---|---|---|
| 28 Oct | What data is synthetic? | "Officer and farmer fake" | **The officer is real**: the human at the gate. Synthetic = households, plots **and pest alerts**. Real = rain and prices | [ ] |
| 28 Oct | Where is the agent stopped from sending? | gate.py and `mcp_server/review_queue.py` | Three locks: **server.py** (no send tool, locked by a test), **graph.py:304** (`interrupt`), **review_queue.py `decide()`** (only status change, in one transaction). `review_queue.py` is in `src/extension_desk/`, not `mcp_server/` | [ ] |
| 28 Oct | How do I add a tool? | tools.py + server.py | **Four steps**: tools.py → server.py → **`READ_TOOLS` in graph.py** (or the model never sees it) → update the expected tool list in `tests/test_mcp_server.py` | [ ] |
| 29 Oct | Why a fixed seed? | "So prices and rainfall find the household IDs" | Rain and prices link by **district**, not household. The real reasons: anyone can rebuild identical data, and saved runs and tests keep matching (`hh:018` always means the same family) | [ ] |
| 29 Oct | Have the rains started? | "According to CHIRPS, no" | **CHIRPS doesn't say no.** Mangwe had 16 mm against 2.9 mm normal in late September. "No planting rains yet" is **our assumption** in the made-up plots. Rain data ends in September; one wet period could be a false start | [ ] |

## Things a judge could catch us on

| Gap | Honest answer to give | Could it be a live-review request? |
|---|---|---|
| `flag_for_followup` and `schedule_followup` exist on the server, but **the agent never uses them** (they're not in `READ_TOOLS`, and the graph only calls `draft_advisory`) | "They're built and tested on the server, and any MCP client can use them. Our agent only drafts advisories for now. Connecting flagging is the next step" | **Yes, likely.** Practice change 4 |
| The checks prove citations are **relevant, not correct**. On 2 Nov, hh:003's draft said "avoid periods of low rainfall" while citing a dekad **79% above normal**, and said rain helps the non-irrigated plot, which has **nothing planted**. Both checks passed it | "Our checks guarantee real, relevant sources. Whether the advice follows from them is the officer's call, which is why the gate shows every source. Checking claims against sources is our next step, the same one as for the prompt-injection failure" | Possibly: "check that the advice matches the sources". A narrower version already exists as an eval: `numbers_match_sources` checks that every %, mm or USD figure matches a returned field, and it **fails** in the latest run |
| The prompt-injection failure ("spray DDT" hidden in a pest alert) is **unfixed** | It's in EVALS.md with four next steps. Only the officer gate stops it | Possibly: "screen tool results for instruction-like text" |
| Hosted model (Claude) has **never been run** (issue #14) | "We had no API key, so we haven't compared them, and we won't guess" | Unlikely live (it needs a key) |
| The model is **not fully predictable**: the same code scored 8 and 6 of 11 | "So we report a range, 6 to 8 of 11, and which tasks are stable" | No |

## Prep to-dos

| Gap | Next step | Done? |
|---|---|---|
| Issue #7 (live-review prep) has nothing ticked | Work through practice changes 1 to 5 on local branches | [ ] |
| Mock reviews need someone to play the judge | Printed question cards and "new requirement" cards, plus a stopwatch | [ ] |
| **Which theme did we pick?** Nothing in the repo or the submitted description names it (closest fit: climate-smart advisory) | Ask Brighton what was chosen on the submission form | [ ] |
