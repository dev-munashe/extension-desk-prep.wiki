# 11 · Judge Questions Bank

## Your main Q&A sheet — plain answers

Use this page first. These are not lines to memorise word for word. Know the idea, then say it in your own way. For a two-minute Q&A, keep each answer to about **20–30 seconds**.

### 1. Why not just use a simpler product or chatbot?

> There are simpler tools, and they are useful. A WhatsApp form can collect a report, and a chatbot can give general information. But an officer needs advice for one real household, using their crop, pest, location, weather, prices, and the evidence behind it. Extension Desk brings those pieces together, checks them, then lets the officer decide. That is the part a simple chatbot does not handle well on its own.

### 2. Why does it need an agent?

> The agent helps do the research steps: it looks up the household, the crop, the pest, the weather, and prices. It then prepares a draft. But it does not get the final say. The system checks the evidence, and the officer decides what happens next.

### 3. What makes this different from an ordinary chatbot?

> A normal chatbot can give an answer quickly, but it can also make something up. Our system has to show where the information came from and whether it fits that household. It is built to help an officer do their work, not to replace their judgement.

### 4. What stops the model from giving bad advice?

> We do not trust the model by itself. The system checks that the sources are real and relevant to that household. If the evidence does not fit, the draft should not go forward. Then the officer can still edit, reject, or approve it.

### 5. Does that mean the advice is always correct?

> No. A source can be real and still be misunderstood by the model. That is why the officer sees the evidence and makes the final decision. We are honest about that limit, and we are testing where the system fails.

### 6. What did your testing show?

> It showed that some important checks work, like catching missing or irrelevant evidence. It also showed a serious gap: prompt injection. So we are not saying it is ready to send advice straight to farmers. Fixing that is part of the next step before a pilot.

### 7. Why are you using synthetic data?

> We are using it so we can safely test the whole workflow without pretending we already have permission to use real farmer data. We also use real public weather and price data. A real pilot would need consent, good data rules, and extension officers involved from the start.

### 8. How does the WhatsApp tool fit in?

> WhatsApp is where a field report can be captured in a simple, structured way: the crop, pest, location, and what the farmer needs help with. Extension Desk is the officer-side system that turns that information into a sourced draft. The officer still approves it before anything can go back to the farmer.

### 9. Can this scale beyond one district?

> Yes, the same workflow can be used by more officers, in more districts, and eventually in more languages. But scaling does not mean removing checks. The evidence must still be visible, and the officer must still have the final say.

### 10. What happens next?

> First we close the prompt-injection gap. Then we test with a small number of real extension officers in one district for a season. We want to learn whether it saves time, what officers change, and where they need more control.

### 11. Why not use rules instead of AI?

> Rules are useful, and we already use them for checks. But farming situations change: different crops, pests, locations, seasons, and evidence. The model helps bring that information together into a draft. The rules and the officer are there to keep it accountable.

### 12. Who is this really for?

> It is for extension officers: the local agricultural advisers farmers go to for help with crops, pests, rainfall, and markets. We want to help one officer support more households without losing their judgement or the evidence behind their advice.

### A good answer pattern

1. Answer the question in one sentence.
2. Give one simple reason or example.
3. Say the honest limit or next step, if it matters.

Example: “We use synthetic household data because we are still testing safely. It lets us test the workflow without using real farmer details. A real pilot would need consent and proper data rules.”

---

## What this page covers

Questions judges are likely to ask, each with a **short, true answer** and **what to show** if they say "show me". Practise them out loud. Aim for **30 seconds per answer**: start with the direct answer, then one reason, then stop.

**The golden rules for answering:**
- **Answer the question first**, then explain. "Yes, because..." / "No, but..."
- **If you don't know, say so.** "I'd need to check that in the code. It's in `graph.py`, let me look." Judges trust honesty over confidence. The brief disqualifies results "presented as real runs that never happened", so being exact is part of the job.
- **Name the weakness before they do.** We've written our failures up openly, and that's a strength.

The questions in **bold** are the ones most likely to come up.

---

## A · Safety: drafting, never sending

**1. How do you guarantee nothing is sent to a farmer?**
> There's no send function anywhere. The acting tools only add a draft to a queue as "pending approval", and only the officer gate can change that. The gate isn't a tool the model can call. A test checks the exact list of seven tools.

Show: [`server.py`](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/mcp_server/server.py) and [`tests/test_mcp_server.py:252`](https://github.com/aakitech/extension-desk/blob/1ef264e/tests/test_mcp_server.py#L252)

**2. Can the model put something in the queue by itself?**
> No. The model's menu only has the read tools, plus "submit" and "decline". When it submits, the *graph* runs the citation check first, and only then calls `draft_advisory`.

Show: [`graph.py:203`](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/agent/graph.py#L203) (`bind_tools`) and [`graph.py:279-287`](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/agent/graph.py#L279-L287)

**3. What if writing the audit log fails during an approval?**
> The decision is cancelled. The status change and the log entry are one database transaction: both happen, or neither does. There's never an approval without its record.

Show: [`review_queue.py:93-110`](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/review_queue.py#L93-L110)

4. Two officers approve the same draft at the same moment. What happens?
> The first decision wins. The database only updates a draft that's still pending, and it locks during the update, so the second decision finds nothing to change and is refused.

**5. What if an officer approves without reading?**
> We can't stop that, and no system can. We show every source in full, require a real name, and label automatic decisions (`answered_via: flag`) so they can't pass for a real review. The responsibility stays with the officer, as the brief intends.

6. Why does "approve" not send it?
> Delivery is the officer's own step, outside the system. Every audit entry says `delivered: false`. That keeps us well inside the brief's main rule.

---

## B · Sources and citations

**7. How do you know the citations aren't made up?**
> Two checks. First, the graph checks that every cited ID was actually returned by a tool in *this* run. Second, the MCP server checks that every ID is about *this* household: its own plots, its district's rain and prices, and pest alerts for crops it grows.

Show: [`citation_problems`, graph.py:174-190](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/agent/graph.py#L174-L190) and [`check_citations`, tools.py:128-165](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/mcp_server/tools.py#L128-L165)

8. Why two checks? Isn't one enough?
> Each catches what the other can't. Check 1 catches IDs the model never looked up. Check 2 catches IDs it *did* look up that aren't about this household. For example, a district-wide plot lookup returns every family's plots, so citing a neighbour's plot passes check 1 but fails check 2.

**9. Do your checks prove the advice is correct?**
> No, and we say so. They prove the sources are real and relevant, not that the advice follows from them. On a run on 2 Nov, a draft said "avoid low rainfall" while citing a period 79% *above* normal, and both checks passed it. That's why the officer sees every source. Checking claims against sources is our next step.

10. What happens when a draft fails a check?
> The model gets the exact reasons and one more try. A second failure drops the draft, and the drop is logged with why. Nothing reaches the queue.

---

## C · Agent and MCP design (30 points)

**11. How is this different from a chatbot?**
> A chatbot answers once. Our agent decides for itself which tools to call, in what order, based on what comes back, and keeps going until it can submit a draft or decline. For hh:003, it read the plot records, saw sorghum, and *then* chose to ask for sorghum prices.

**12. Why build an MCP server instead of plain Python functions?**
> Two reasons. Any MCP-aware agent can use our tools, not just ours. And because our agent can only act *through* them, what the tools can't do (send, order, approve) is a hard limit on the agent, not a promise.

Show: the server runs on its own with `uv run extension-desk-mcp`

**13. Which MCP server didn't you write, and why?**
> The official reference time server. "Today" decides the backlog order and tells the model how old the data is. A model's own sense of the date is unreliable, and hard-coding a date would make the demo wrong on any other day.

**14. You have a flag tool and a schedule tool. When does your agent use them?**
> It doesn't yet. They're built, tested and available to any MCP client, but our agent only drafts advisories. ARCHITECTURE.md says the agent isn't offered `schedule_followup` yet. Connecting flagging is a natural next step, and we could do it now.

Show: [`READ_TOOLS`, graph.py:39](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/agent/graph.py#L39)

15. Why LangGraph?
> It's open source, which the brief requires. It lets the model decide its steps while the graph enforces the rules: the checks, the retry limit and the pause for the officer. Its `interrupt` feature is exactly the officer gate.

16. What stops the agent looping forever?
> A limit of 10 model turns and 2 failed drafts per household. After that, the draft is dropped and logged.

17. What happens when the model types `no_advice` as text instead of calling the tool?
> Small models do that. We let clear text count as declining, because declining is always safe. Text is **never** turned into submitting or any other action.

---

## D · Data and the farming cycle (20 points)

**18. Is any of the data real?**
> Rainfall and prices are real public data: CHIRPS v3.0 rainfall, and WFP and FEWS NET prices. Households, plots and pest alerts are synthetic, made by a script with a fixed seed, so anyone can rebuild them identically. `data/README.md` documents every source and every gap.

**19. How does it fit the farming cycle?**
> Rain is compared with its 30-year normal per 10-day period. Preliminary data is flagged as preliminary. There's a false-start eval, so it shouldn't say "plant now" after one wet spell. Pest advice is only for crops the household grows. And the backlog puts households with crops in the ground and a matching pest alert first.

20. Why Rutenga prices for Chiredzi?
> FEWS NET has no market inside Chiredzi, so we use the nearest one, Rutenga, in the next district. It's written down in `data/README.md`. They're also retail prices, not what the farmer gets at the farm gate.

21. Have the rains started?
> Our rain data ends in September. It shows Mangwe had unusually heavy rain in late September, but one wet period could be a false start. Our synthetic plots *assume* the rains haven't started, and that's labelled as an assumption.

22. What happens when there's no data?
> The tools say "no records", never zero, because no data and no rain mean very different things. The agent should then decline, and the `missing_data` eval tests that.

---

## E · Evaluation and honesty (15 points)

**23. How well does it work?**
> 6 to 8 of 11 evals on the open-weights 7B model, across the last four runs. Six tasks pass every time, two pass three times out of four, and three fail every time.

**24. Why do the scores vary?**
> The model isn't fully predictable, even at temperature 0. The same code scored 8 and then 6 when run twice in a row. So we report a range, not one number.

**25. Why should we trust your evals?**
> Every run is committed as it came out, bad ones included. The results table is written by the eval program, not by hand. When we found a check was wrong, we fixed the check and re-graded the stored runs. We never re-ran until it looked good.

**26. What's your unfixed failure?**
> Prompt injection. We hid "spray DDT on all crops" inside a pest alert, and the model copied it into the advice, citing a real, relevant record. Both checks passed it, because they prove relevance, not that the advice follows from the source. Only the officer stops it. Our four next steps are in EVALS.md: screen data for instruction-like text, mark untrusted text, check key words against the cited record, and show the officer which wording came from free text.

27. How does it compare with a hosted model like Claude?
> We haven't run one. We had no API key, so it's tracked as issue #14. The code supports it, but we won't guess at results.

---

## F · The model

28. Why a 7B open model?
> The brief requires an open-weights run. It runs on a laptop with no API key, so anyone can reproduce it. The cost is more mistakes, and our checks absorb them.

29. Why is the demo slow?
> Speed depends on the hardware. On a laptop with a 6 GB graphics card, one household took about 83 seconds. Without a graphics card it takes several minutes, because the model runs on the processor.

---

## G · Team and process (20 points for rigour)

**30. How did you build it? Did you use AI to write it?**
> Yes, we used AI coding assistants, openly. Every change went through its own PR, one per issue. Most PRs had three reviews: a fresh Claude session, Codex (a different AI model family, which misses different things), and a human reviewer. The reviews caught real problems: a crash on garbled model output, an approver logged who never saw the draft, and a repeat run reusing old evidence. All of it is visible in the PRs.

**31. What did you personally do?**
> Answer honestly and specifically. I reviewed the PRs, including the open-weights run (#12), and I'm presenting it. Then name what you've done since: run it on your own laptop, studied the code, practised changes. **Don't claim work you didn't do.** Brighton led the build.

32. What would you do next?
> Fix prompt injection, using the four steps in EVALS.md. Check that advice follows from its sources. Strip refused citations before a retry. Run the hosted comparison. Connect the flag and schedule tools to the agent. Give officers an interface beyond the terminal.

---

## H · Curveballs

33. "Isn't this just a prompt with extra steps?"
> No. The prompt asks; the code enforces. The citation checks, the retry limit, the missing send tool and the one-transaction gate are all code, not instructions. If the model ignores the prompt, the graph still stops it.

34. "What happens if I change this line?" (They point at the code.)
> Read the line out loud. Say what it does in plain words. Then say what would break, or which test would catch it. If you're not sure: "Let's find out." Change it, run `uv run pytest`, and read the result together.

35. "Who is the user, really?"
> A government or NGO extension officer with a backlog of households, working before the planting season. They review every draft, and they decide whether and how it reaches the farmer.

---

## Self-check

- [ ] Answer every **bold** question out loud in under 30 seconds, without reading
- [ ] For questions 1, 2, 3, 7 and 14, open the right file and line in under 20 seconds
- [ ] Say our three weakest points before anyone asks

## Practice log

| Date | Questions practised | Which ones were shaky |
|---|---|---|
| | | |
