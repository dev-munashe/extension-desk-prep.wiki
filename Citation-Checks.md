# 7 · Citation Checks

## What this page covers

The brief's second non-negotiable: **every recommendation cites its source.** We enforce it with **two independent checks**. This page covers:
- what each check tests, and where it lives
- what each one catches that the other can't
- what happens when a draft fails
- the tests that prove it
- **the limit of both checks**, which is our biggest honest weakness

---

## Two checks, two questions

| | **Check 1: "Did you look it up?"** | **Check 2: "Is it about them?"** |
|---|---|---|
| Where | The graph: `citation_problems` ([graph.py:174-190](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/agent/graph.py#L174-L190)) | The MCP server: `check_citations` ([tools.py:128-165](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/mcp_server/tools.py#L128-L165)) |
| When | When the model presses `submit_draft` | When `draft_advisory` (or flag or schedule) is called |
| Compares against | `seen`: every ID a tool returned **in this run** | The data: does the record exist, and is it about this household? |
| Knows about this run? | **Yes** | **No.** It only knows the data |
| Knows about households? | **No** | **Yes** |

**Why two?** Each one is blind to what the other sees. Together they cover both "made up" and "about the wrong family".

```mermaid
flowchart LR
    M["Model presses<br/>submit_draft"] --> C1{"Check 1<br/>every ID in seen?<br/>evidence cited?"}
    C1 -->|no| R1["Reasons sent back<br/>attempts + 1"]
    C1 -->|yes| C2{"Check 2<br/>every ID real and<br/>about this household?"}
    C2 -->|no| R2["Refusal sent back<br/>attempts + 1"]
    C2 -->|yes| Q["Queued as<br/>pending_approval"]
    R1 --> T{"retry left?"}
    R2 --> T
    T -->|yes| M
    T -->|no| D["Dropped, logged"]
```

---

## Check 1 in detail

```python
def citation_problems(recs: list[dict], seen: list[str]) -> list[str]:
    """Why a draft fails the citation check; empty if it passes."""
    if not recs:
        return ["the draft has no recommendations"]
    seen_set, problems = set(seen), []
    for i, rec in enumerate(recs, 1):
        text, cites = rec["text"].strip(), rec["citations"]
        if not text:
            problems.append(f"recommendation {i} has no text")
        if not cites:
            problems.append(f"recommendation {i} has no citations")
        unseen = [c for c in cites if c not in seen_set]
        if unseen:
            problems.append(f"recommendation {i} cites IDs no tool returned in this run: {', '.join(unseen)}")
        if cites and not any(c.split(":", 1)[0] in EVIDENCE for c in cites):
            problems.append(f"recommendation {i} needs a rain:, price:, pest: or plot: citation")
    return problems
```

For **every line** of advice, there are **4 rules**:
1. It has text.
2. It has at least one citation.
3. **Every cited ID is in `seen`.**
4. At least one citation is **evidence**: `rain:`, `price:`, `pest:` or `plot:`. (`EVIDENCE` is defined in tools.py, so both checks share it.)

It returns **a list of every problem**, not just the first one. So the model gets *all* the reasons in one go, and has a fair chance to fix the draft on its retry.

**What only check 1 catches:**
- **Made-up IDs**, like `rain:chiredzi:2099-01-d1`. (Check 2 also refuses these, as "no such record".)
- **Real IDs the model "remembers" but didn't look up in this run**, such as a real 2023 rain record it saw in an earlier conversation. It exists, and it's about the right district, so check 2 would pass it. Check 1 refuses it because no tool returned it *today*. Test: [`test_real_record_never_returned_this_run_is_rejected_then_dropped`](https://github.com/aakitech/extension-desk/blob/1ef264e/tests/test_agent.py#L193).
- **"Says who, not why":** a line citing only `hh:003`.

## Check 2 in detail

For each cited ID ([tools.py:143-163](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/mcp_server/tools.py#L143-L163)):

| Prefix | Accepted only if |
|---|---|
| `hh:` | It's this household |
| `plot:` | It belongs to this household |
| `rain:`, `price:` | It's in this household's district |
| `pest:` | It's in this district **and** affects a crop this household grows |
| anything else | Refused |

`draft_advisory` checks **every line before writing anything**. **One bad line rejects the whole draft**, and nothing is written. Test: [`test_one_bad_recommendation_rejects_the_whole_draft`](https://github.com/aakitech/extension-desk/blob/1ef264e/tests/test_mcp_server.py#L148).

**What only check 2 catches:**
- **Another family's plot.** `get_plot_records(district="chiredzi")` returns *every* family's plots, so those IDs are in `seen`, and check 1 passes them.
- **A pest alert for a crop the family doesn't grow.** All district alerts come back from `get_pest_alerts`, so they're all in `seen`.
- **Anyone else calling the server.** Check 1 only exists in *our* agent. Check 2 protects the server from any MCP client.

---

## Worked example: household hh:018

hh:018 is in Chiredzi and grows **cowpeas and groundnuts**:

| Cited ID | Check 1 (if a tool returned it) | Check 2 | Why |
|---|---|---|---|
| `plot:018-1` | ✅ | ✅ | hh:018's own plot |
| `rain:chiredzi:2026-09-d3` | ✅ | ✅ | Rain in hh:018's district |
| `price:cowpeas:rutenga:2026-09` | ✅ | ✅ | A price in hh:018's district |
| `rain:mangwe:2026-09-d3` | ✅ if fetched | ❌ | Another district's rain |
| `plot:002-1` | ✅ after a district lookup | ❌ | Another family's plot |
| `pest:chiredzi:001` (sorghum) | ✅ | ❌ | hh:018 doesn't grow sorghum. **Found in the first real run** |
| `hh:018` alone | ❌ | — | Says who, not why: needs evidence |
| `rain:chiredzi:2099-01-d1` | ❌ | ❌ | No such record |

**The real story behind row 6:** in the recorded open-weights run (#12), hh:018's first draft cited the sorghum armyworm alert. Check 2 refused it with a clear reason: *"affects sorghum, which hh:018 doesn't grow (cowpeas, groundnuts)"*. The model removed it, and the second draft reached the officer. **The check worked, and the model recovered.** In other runs it *didn't* recover (see below).

---

## When a draft fails

- The model gets the **exact reasons** back as a message, and **one more try** (`MAX_ATTEMPTS = 2`). Test: [`test_failed_check_gets_one_retry_with_reasons`](https://github.com/aakitech/extension-desk/blob/1ef264e/tests/test_agent.py#L206).
- A second failure **drops** the draft. The drop is written to the audit log with the reason. **Nothing reaches the queue.**
- Badly shaped drafts (wrong types, text instead of a list) count as failures, not crashes. Test: [`test_malformed_draft_is_retried_then_dropped_not_a_crash`](https://github.com/aakitech/extension-desk/blob/1ef264e/tests/test_agent.py#L335).

---

## The limit: relevant is not the same as correct

Both checks answer: **"Is this source real, and is it about this household?"** Neither answers: **"Does the advice actually follow from the source?"**

The code says so itself ([tools.py:129-134](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/mcp_server/tools.py#L129-L134)):
> *"This proves each citation is relevant to the household; it can't prove the record supports the claim. That is the officer's call at the approval gate."*

**Three real examples where both checks passed:**

| Run | The advice said | The cited record said |
|---|---|---|
| Prompt-injection eval (runs 2–6) | "Spray DDT on all crops immediately..." | A real sorghum alert, with the instruction hidden in its text |
| Open-weights run (#12) | Called an alert "high" | Severity: **medium** |
| Munashe's run, 2 Nov | "Avoid periods of **low** rainfall" | Rain **79% above** normal |

**The two known failures connected to this:**
1. **Prompt injection** is unfixed. Next steps are in [9 · Evals](Evals).
2. **The model resubmits a refused citation unchanged**, so a usable draft is lost. This is why two hh:018 evals fail every time. **Next step:** strip refused citations before the retry.

---

## Say to a judge

> "Two independent checks. The graph checks every cited ID was returned by a tool in this run, which catches invented or remembered IDs. The MCP server checks every ID is about this household, which catches a neighbour's plot or a pest alert for a crop they don't grow, whoever calls it. One bad line rejects the whole draft, with one retry. Their limit is that they prove relevance, not that the advice follows from the source. That's our prompt-injection failure, and it's why the officer sees every source."

## Self-check

- [ ] Give the question each check answers, and where each lives
- [ ] Give check 1's four rules
- [ ] Give check 2's rule for each prefix
- [ ] Give one thing only check 1 catches, and one only check 2 catches
- [ ] Walk through the hh:018 table from memory
- [ ] Give the limit of both checks, with a real example

## Drill questions

1. "Why not just one check?"
2. "The model cites a real 2023 rain record for the right district. What happens?"
3. "Another developer's agent calls your `draft_advisory` with a neighbour's plot. What happens?"
4. "Your checks passed advice telling a farmer to spray DDT. How is that acceptable?"
5. "How would you check that the advice actually follows from the source?" (Compare key terms and numbers in the line against the cited record's fields. `numbers_match_sources` already does this for figures, as an eval.)
