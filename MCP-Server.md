# 5 · MCP Server and the 7 Tools

## What this page covers

Our own MCP server: every tool, what it takes in, what it gives back, and why none of them can send anything. **This is the centre of "agentic depth & MCP craft" (30 points)**, the biggest category.

Key files:
- [`mcp_server/server.py`](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/mcp_server/server.py): the 7 tools as the outside world sees them
- [`mcp_server/tools.py`](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/mcp_server/tools.py): what each tool actually does
- [`tests/test_mcp_server.py`](https://github.com/aakitech/extension-desk/blob/1ef264e/tests/test_mcp_server.py): the tests

---

## How the two files split the work

| `server.py` | `tools.py` |
|---|---|
| The **shop window**: names the tools, describes them for the model, and labels them | The **kitchen**: plain Python functions that do the work |
| Each tool is a few lines that call the matching function in `tools.py` | Can be tested directly, without MCP |
| Built with **FastMCP**, the official MCP Python library's easy way to make a server | Reads data only through `DataStore`; writes only to the review queue |

Here is one tool in `server.py` ([lines 38-46](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/mcp_server/server.py#L38-L46)):

```python
    @mcp.tool(annotations=READ)
    def get_rainfall(district: str, start: str = "", end: str = "") -> dict:
        """Dekadal (10-day) CHIRPS rainfall for a district against its 1991-2020 normal: ...
        Records end at the latest published dekad, usually a few weeks before today, so call with no dates for the
        latest 6 dekads. ..."""
        return tools.get_rainfall(store, district, start, end)
```

- `@mcp.tool(...)` means "offer this function as a tool over MCP".
- `annotations=READ` labels it **read-only**.
- **The text in `"""..."""` is what the model reads** to decide when and how to use the tool. Those words matter: the "call with no dates" line was added because the model kept asking for October rain, which doesn't exist yet.
- The last line hands the work to `tools.py`.

---

## The 4 read tools

Every read tool returns **the records it used, plus a `citations` list of their IDs.** That list is what the agent is allowed to cite.

| Tool | Takes | Gives back | Worth knowing |
|---|---|---|---|
| `get_plot_records` | `household_id` **or** `district`, exactly one | Households with their plots | A district lookup returns *every* family's plots. That's why citation check 2 exists |
| `get_rainfall` | `district`, optional `start`/`end` | Total, normal, departure, anomaly %, and each dekad | No dates = the latest 6 dekads. **No records → "no records", never 0 mm.** Flags `includes_preliminary` |
| `get_prices` | `district`, optional `crop`, `market`, `since` | Price series per market and crop, with first, latest and % change | Asking for a crop that doesn't exist there raises an error listing what *is* available, instead of looking like missing data |
| `get_pest_alerts` | `district`, optional `since` | Alerts, newest first | Returns every alert in the district; check 2 filters by crop |

## The 3 acting tools

The brief requires **at least one tool that acts**. Ours act by **adding an item to the officer's review queue**, and nothing more.

| Tool | Queues | Checks before writing |
|---|---|---|
| `draft_advisory` | An advisory (1+ recommendations, each with citations) | Household exists; every line has text and citations; **every citation passes check 2**; every line cites real evidence (`rain:`, `price:`, `pest:` or `plot:`). **One bad line rejects the whole draft** |
| `flag_for_followup` | A flag asking an officer to follow up | Household exists; a reason; citations pass check 2 |
| `schedule_followup` | A *proposed* visit on a date | Household exists; a reason; date is `YYYY-MM-DD` and not in the past; citations pass check 2 |

Every acting tool returns a note: *"Queued for officer review. Nothing has been sent to the household."* The visit one says: *"Nothing has been booked or sent."*

**The gap to know about:** our **agent only uses `draft_advisory`**. The flag and schedule tools work, and are tested, and any MCP client can use them, but our graph doesn't offer them to the model. ARCHITECTURE.md says so. It's a likely live-review request: "make the agent flag high-risk households."

---

## Why none of them can send

Three layers. Learn them in this order:

1. **No such tool exists.** There's no send, order, approve or book tool. And a test locks the list:

   ```python
   def test_server_exposes_exactly_the_issue_tools_with_hints(store, queue):
       listed = asyncio.run(build_server(store, queue).list_tools())
       assert {t.name for t in listed} == TOOLS  # no approve, send or order tool
   ```
   [tests/test_mcp_server.py:252](https://github.com/aakitech/extension-desk/blob/1ef264e/tests/test_mcp_server.py#L252). If anyone adds an 8th tool, this test fails.

2. **The server can't approve anything.** The review queue's `decide()` is never exposed as a tool. **No tool can approve its own output.**

3. **Every tool is labelled honestly.** The same test checks that only `get_` tools are marked read-only, and that no tool is marked "open world" (`openWorldHint=False`), meaning none of them reaches outside the system.

---

## Citation check 2 lives here

`check_citations` ([tools.py:128-165](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/mcp_server/tools.py#L128-L165)) is called by every acting tool:

| Cited ID | Accepted only if |
|---|---|
| `hh:...` | It's this household |
| `plot:...` | It belongs to this household |
| `rain:...` / `price:...` | It's for this household's district |
| `pest:...` | It's for this district **and** affects a crop this household grows |
| Unknown ID | Refused: "no such record" |

**Why it's in the server, not just the agent:** any MCP client could call `draft_advisory`, not only our agent. The server protects itself, whoever is calling.

**What it can't do:** the code comment says it plainly: *"This proves each citation is relevant to the household; it can't prove the record supports the claim. That is the officer's call at the approval gate."*

---

## The server runs on its own

```powershell
uv run extension-desk-mcp
```

That starts just the server. To try the tools by hand in a browser, use the free MCP Inspector:

```powershell
npx @modelcontextprotocol/inspector uv run extension-desk-mcp
```

This is a good thing to show a judge: **it's a real, standalone MCP server**, not a proxy for one endpoint (which the brief disqualifies).

## The other server: the one we didn't write

The official **reference `time` server** (`mcp-server-time`, a pinned version). We use one tool from it, `get_current_time`, for Africa/Harare.

**The one-line reason:** "today" decides the backlog order and tells the model how old the data is, and a model's own sense of the date is unreliable.

**One honest gap** (from ARCHITECTURE.md): `schedule_followup` checks dates against the server computer's own clock, not the time server.

---

## Say to a judge

> "Our MCP server has 7 tools: 4 read tools that return records plus their IDs, and 3 acting tools that only add items to an officer's queue. None can send, order or approve, and a test locks that exact list. Every acting tool checks that each citation is about this household, so the server protects itself whoever calls it. It runs standalone, so any MCP client can use it."

## Self-check

- [ ] Name all 7 tools, and say which are read and which act
- [ ] Explain the split between server.py and tools.py
- [ ] Explain why the tool description text matters, with an example
- [ ] Give the three layers of "why nothing can be sent"
- [ ] Explain why check 2 is in the server and not only in the agent
- [ ] Name the gap with flag and schedule, and say it honestly
- [ ] Start the server on its own

## Drill questions

1. "Isn't this just a wrapper around a CSV file?" (No: 7 tools, 5 datasets, our own checks and a review queue. It's not one endpoint passed through.)
2. "What happens if another agent calls `draft_advisory` with a neighbour's plot?"
3. "Show me how you'd add an 8th tool." (Four steps: tools.py → server.py → `READ_TOOLS` in graph.py → update the test.)
4. "Why does `get_rainfall` return 'no records' instead of zero?"
5. "What's the difference between a read tool and an acting tool in your code?"
