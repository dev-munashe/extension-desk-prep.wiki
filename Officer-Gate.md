# 8 · Officer Gate and Audit Log

## What this page covers

The brief's **first** non-negotiable: **the agent drafts, never sends, and a named officer approves.** This page covers:
- how the pause works in LangGraph
- what the officer sees and can do
- how a decision is recorded
- the **invariant** and the tests that prove it

The team's own process rules said the PR implementing this gate had to state the invariant and test it directly. That's PR #11.

Key files:
- [`agent/graph.py`](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/agent/graph.py), `officer_gate` node: the pause
- [`agent/cli.py`](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/agent/cli.py), `ask_officer`: the questions on screen
- [`agent/gate.py`](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/agent/gate.py): checks the answer
- [`review_queue.py`](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/review_queue.py), `decide()`: the transaction
- [`agent/audit.py`](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/agent/audit.py): the log

---

## The invariant

> **Nothing leaves `pending_approval` without an officer's decision. Every decision has its audit entry (inputs, outputs, timestamp, officer). A decision happens at most once.**

Learn it word for word. Everything on this page is how the code makes it true.

---

## How the pause works

```mermaid
sequenceDiagram
    participant Graph as Graph (officer_gate)
    participant CLI as CLI (run_household)
    actor Officer
    participant Gate as gate.decide
    participant Queue as queue.decide
    participant Log as audit log

    Graph->>Graph: fetch every cited record in full
    Graph-->>CLI: interrupt(draft + sources): graph is FROZEN
    CLI->>Officer: show draft, every source, ask a / e / r
    Officer->>CLI: r + reason
    CLI->>Graph: Command(resume=answer): graph continues
    Graph->>Gate: decide(decision, officer, edits...)
    Gate->>Gate: check the answer is valid
    Gate->>Queue: decide(item, status, officer, log=...)
    Queue->>Queue: BEGIN IMMEDIATE (lock)
    Queue->>Queue: UPDATE ... WHERE status = pending
    Queue->>Log: append audit entry
    Queue->>Queue: COMMIT (or ROLLBACK if anything failed)
    Graph-->>CLI: outcome: rejected, delivered = false
```

**Two LangGraph features do the pausing:**
- **`interrupt(...)`** ([graph.py:304](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/agent/graph.py#L304)) **stops the graph** and hands a package (the draft, the sources and any error) to whoever is running it.
- **`Command(resume=reply)`** ([cli.py:168](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/agent/cli.py#L168)) **restarts it**, with the officer's answer as the return value of `interrupt`.

The **checkpointer** (`InMemorySaver`) remembers exactly where the graph stopped, so it continues from the same spot.

**If the answer is invalid** (no name, an unknown decision, every line deleted), the gate shows the error and asks **again**, in a loop ([graph.py:303-319](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/agent/graph.py#L303-L319)). **Nothing is recorded until a valid answer arrives.** Test: [`test_gate_asks_again_through_the_streaming_loop`](https://github.com/aakitech/extension-desk/blob/1ef264e/tests/test_agent.py#L622).

---

## What the officer sees, and can do

**Sees** (`show`, [cli.py:71-84](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/agent/cli.py#L71-L84)):
- each recommendation, with the IDs it cites
- **every cited record in full**, with its `source` (CHIRPS, FEWS NET or synthetic)

**Can do** (`ask_officer`, [cli.py:87-101](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/agent/cli.py#L87-L101)):

| Key | Decision | Details |
|---|---|---|
| `a` | Approve | Signed off as it is |
| `e` | Edit | Line by line: **Enter** keeps a line, **`-`** removes it, or type new text. **Citations stay attached** to each line. Status becomes `approved` with the edited version |
| `r` | Reject | Optional reason |

**Rules enforced by `gate.decide`** ([gate.py:18-51](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/agent/gate.py#L18-L51)):
- There must be an officer name. A blank name is refused.
- The decision must be exactly `approve`, `edit` or `reject`. Something like "send" is refused.
- An edit needs one text per line.
- **Removing every line is refused:** *"every line was removed; reject the draft instead"*.
- Edits only come with "edit", not with "approve".

Test for all of these: [`test_gate_rejects_bad_answers_and_records_nothing`](https://github.com/aakitech/extension-desk/blob/1ef264e/tests/test_agent.py#L302).

---

## `answered_via`: real review or automatic?

| Value | Means | When |
|---|---|---|
| `prompt` | **A person** typed the answer, with the draft in front of them | The normal demo |
| `flag` | **A fixed answer** from `--decide approve/reject`. Nobody read this draft | Tests, rehearsals, recorded runs |

Every audit entry carries it. **A scripted approval can never pass for a reviewed one.** A Claude review on PR #11 found the log could name an approver who never saw the draft, and this is the fix.

Also: **there's no default officer name.** `--decide` without `--officer` refuses to run, and the interactive demo keeps asking until you type a name. Tests: [`test_demo_refuses_a_scripted_decision_without_an_officer`](https://github.com/aakitech/extension-desk/blob/1ef264e/tests/test_agent.py#L377) and [`test_demo_asks_until_it_gets_an_officer_name`](https://github.com/aakitech/extension-desk/blob/1ef264e/tests/test_agent.py#L399).

---

## The transaction: how the invariant is kept

[review_queue.py:80-111](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/review_queue.py#L80-L111). Each line, and which part of the invariant it protects:

| Code | Plain meaning | Protects |
|---|---|---|
| `conn.execute("BEGIN IMMEDIATE")` | Start a transaction **and lock** the database now | At most once: no two decisions at the same moment |
| `UPDATE items SET status = ?, decided_by = ?, ... WHERE id = ? AND kind = ? AND status = ?` with `PENDING` | Change the item **only if it's still pending** | At most once: a second decision finds nothing to change |
| `if cur.rowcount != 1: raise ValueError(... "is not pending")` | Nothing changed? Then refuse loudly | At most once |
| `log(item)` | Write the audit entry **inside** the transaction | Every decision has its entry |
| `conn.execute("COMMIT")` | Save both together | — |
| `except BaseException: conn.execute("ROLLBACK")` | Anything failed? **Undo everything** | Never a decision without its entry |

**The database itself also refuses bad statuses.** The table only allows `pending_approval`, `approved` or `rejected` ([review_queue.py:32-33](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/review_queue.py#L32-L33)). There's no "sent" status at all.

**And only one place calls `decide()`:** the gate. The MCP server never exposes it, so **no tool can approve its own output.**

### The tests that prove the invariant

| Test | What it proves |
|---|---|
| [`test_no_decision_without_its_audit_entry`](https://github.com/aakitech/extension-desk/blob/1ef264e/tests/test_agent.py#L283) | Makes the audit log fail ("disk full") during an approval. **The item stays pending: rolled back** |
| [`test_a_decision_happens_once`](https://github.com/aakitech/extension-desk/blob/1ef264e/tests/test_agent.py#L274) | A second decision on the same item is refused; the first one stands |
| [`test_approved_draft_is_logged_with_inputs_outputs_time_and_officer`](https://github.com/aakitech/extension-desk/blob/1ef264e/tests/test_agent.py#L126) | The entry has everything the brief asks for |
| [`test_rejected_draft_is_logged_and_nothing_is_sent`](https://github.com/aakitech/extension-desk/blob/1ef264e/tests/test_agent.py#L158) | Rejection is logged, `delivered: false` |
| [`test_officer_edit_keeps_citations_and_logs_both_versions`](https://github.com/aakitech/extension-desk/blob/1ef264e/tests/test_agent.py#L170) | An edit keeps the citations, and the log holds the original **and** the edited version |

The first test is the one to show a judge. It **breaks the log on purpose** and proves the approval doesn't happen.

---

## The audit log

[audit.py](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/agent/audit.py), `state/audit.jsonl`: **one JSON line per event**.
- The file is **only ever opened for adding** (`"a"` mode). Nothing is changed or deleted.
- `os.fsync` forces each line onto the disk straight away, so a crash can't lose it.

**Three kinds of event:**

| Event | Written when | Holds |
|---|---|---|
| `officer_decision` | The officer decides | `item_id`, `household_id`, `decision`, `status`, **`officer`**, `answered_via`, **`inputs`** (original draft, citations, who created it and when), **`outputs`** (final version, `delivered: false`), `note`, **`timestamp`** |
| `no_advice` | The agent declines | The reason, how it declined, what it had seen |
| `draft_dropped` | The agent gave up | The reason, attempts, what it had seen |

**The brief asks for inputs, outputs, timestamp and the named approver.** The `officer_decision` entry has all four.

See your last entry: `Get-Content state\audit.jsonl -Tail 1`

---

## "Approved" does not mean "sent"

> **Approval means the officer has signed off. Nothing is delivered from here: sending the advisory to the household is the officer's own step.** ([gate.py](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/agent/gate.py), top comment)

Every entry says `"delivered": false`. There is **no code anywhere** that delivers.

## Honest limits

- **An officer can approve without reading.** No system can stop that. We show every source, require a name, and label automatic decisions.
- **The demo's interface is a terminal.** A real officer would need something friendlier. That's listed as future work.
- **The audit log is a file on one computer.** Append-only in code, but someone with access to the computer could edit it. A real deployment would need tamper-evident storage.

---

## Say to a judge

> "The graph pauses with LangGraph's interrupt. The officer sees every recommendation and every cited record with its source, and approves, edits or rejects under their own name. The decision and its audit entry are one SQLite transaction: we have a test that breaks the log on purpose and shows the approval rolls back. A draft can only be decided while it's pending, so never twice. Automatic decisions are labelled, so they can't pass as a real review. And approval means signed off, never sent."

## Self-check

- [ ] Say the invariant word for word
- [ ] Explain `interrupt` and `Command(resume=...)` in plain words
- [ ] Give the rules `gate.decide` enforces
- [ ] Explain each line of the transaction table, and which part of the invariant it protects
- [ ] Name the test that breaks the log on purpose, and what it proves
- [ ] Explain `answered_via` and why it exists
- [ ] Give the three audit event types
- [ ] Give one honest limit

## Drill questions

1. "Show me where the program stops for the officer."
2. "What if the disk fills up while writing the log during an approval?"
3. "Two officers approve at once. What happens?"
4. "How do I know an approval in your log came from a person who read the draft?"
5. "Can the agent approve its own draft?"
6. "Change this so credit flags need **two** officers." (A likely live-review request. You'd need a new status between pending and approved, a second decision step, and a test that one approval isn't enough.)
