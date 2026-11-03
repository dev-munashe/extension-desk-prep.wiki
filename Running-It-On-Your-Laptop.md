# Running It on Your Laptop


---

## What this page covers

How Extension Desk was set up on Munashe's laptop, the commands you'll use every day, how long things take on this machine, and what to do when something goes wrong.

---

## The laptop

| | |
|---|---|
| Processor | Intel Core i5-8365U (4 cores) |
| Memory | 16 GB |
| Graphics | Intel UHD 620, built in. **No separate graphics card**, so the AI model runs on the processor |
| Free disk | About 56 GB before setup. The model uses 4.7 GB |

**What that means:** everything works, but the model is slow here. The team's rehearsal laptop has a 6 GB graphics card and took **83 seconds** per household. This laptop took **12.7 minutes**.

---

## What was installed (2 Nov 2026)

| Tool | What it is | How it was installed |
|---|---|---|
| **uv** 0.13.6 | Installs the project's Python packages and runs the project | `winget install --id astral-sh.uv -e` |
| **Ollama** 0.40.13 | Runs AI models on your own computer | `winget install --id Ollama.Ollama -e` |
| **qwen2.5:7b** | The open-weights AI model, 4.7 GB | `ollama pull qwen2.5:7b` |
| Project packages | LangGraph, the MCP SDK and the rest | `uv sync`, run inside the `extension-desk` folder |

`winget` is Windows' built-in app installer, which you use from the command line.

---

## Everyday commands

Run these in **PowerShell**, from the `extension-desk` folder (`C:\Users\User\extension-desk`).

```powershell
uv run pytest                                   # all 138 tests; ~4.5 min here
uv run extension-desk demo --limit 1            # one household; you type your name and decide at the gate
uv run extension-desk demo --limit 1 --decide reject --officer "practice"   # same, but answers automatically
uv run extension-desk demo --district mangwe --limit 1                      # the other district
uv run extension-desk eval --task missing_data  # one eval task (each takes minutes here)
ollama list                                     # check the model is downloaded
```

Useful options for `demo`:

| Option | What it does |
|---|---|
| `--limit N` | How many households. `0` means the whole district |
| `--district chiredzi` / `mangwe` | Which district |
| `--officer NAME` | Your name for the log, so it doesn't ask |
| `--decide approve` / `reject` | Answer the gate automatically. It's logged as `answered_via: flag`, so it can't pass for a real review |
| `--quiet` | Hide the live list of tool calls |

**Where output goes** (none of it is saved to git):
- `state/audit.jsonl`: every decision. See the last one with `Get-Content state\audit.jsonl -Tail 1`
- `state/review_queue.sqlite3`: the in-tray
- `state/runs/<date-time>/`: the transcript of each run

---

## Measured on this laptop

| What | Time | Result |
|---|---|---|
| `uv run pytest` | 4 min 39 s | **138 passed** |
| `demo --limit 1 --decide reject` (hh:003) | 761 s (12.7 min) total; 739.7 s for the household itself | Draft passed both citation checks on the first try; reached the gate; rejected automatically; `delivered: false` |

The full output of that run is traced step by step in the [Code Tour](Code-Tour).

**How to practise with a slow model:**
- Use `uv run pytest` to check code changes. Most tests don't need the model at all.
- Run the full demo once at the end, and read the wiki while it works.

---

## When something goes wrong

| You see | Do this |
|---|---|
| `uv : The term 'uv' is not recognized` | Close the terminal and open a new one, so it picks up the new install |
| `Can't start the model ... Ollama isn't reachable` | Start the Ollama app (search "Ollama" in the Start menu). Its icon appears near the clock |
| `Ollama is running but 'qwen2.5:7b' isn't pulled` | `ollama pull qwen2.5:7b` |
| `Outcome: dropped` | Not a bug. The citation check rejected the draft twice, and that's the guard working. Run it again for a draft that reaches the gate |
| A different household, different wording or a different time | Normal. The model isn't fully predictable |

---

## The golden rule

**Never commit or push to `main` in `extension-desk`.** The entry was judged on commit `1ef264e`, and commits after the deadline disqualify. For practice changes:

```powershell
git checkout -b practice/1-change-a-limit     # a local branch, just for practice
# ...make the change, run uv run pytest...
git checkout main                             # go back to the submitted version
```

## Self-check

- [ ] Run the tests from memory, and say how many there are
- [ ] Run one household and answer the gate yourself, with `a`, `e` or `r`
- [ ] Find your decision in `state/audit.jsonl` and point to `officer`, `answered_via` and `delivered`
- [ ] Say why the demo is slow on this laptop
