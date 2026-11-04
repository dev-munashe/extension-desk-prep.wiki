# 4 · Data Layer

## What this page covers

The 5 data files, where each one comes from, what's real and what's made up, the one piece of code that reads them (`DataStore`), and the honest gaps. This is where "**fit to the farming cycle**" (20 points) and "**defensibility**" (10 points) start.

Key files:
- [`data/`](https://github.com/aakitech/extension-desk/tree/1ef264e/data): the CSV files
- [`data/README.md`](https://github.com/aakitech/extension-desk/blob/1ef264e/data/README.md): where every file came from, and every gap
- [`src/extension_desk/data.py`](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/data.py): `DataStore`
- [`scripts/`](https://github.com/aakitech/extension-desk/tree/1ef264e/scripts): the scripts that rebuild the data

---

## The big idea

> **Real public data where it exists. Made-up data where real people would be involved. Every row has an ID the agent must cite.**

```mermaid
flowchart LR
    A["CHIRPS<br/>(satellite rain)"] -->|fetch_rainfall.py| R[rainfall.csv]
    B["WFP + FEWS NET<br/>(market prices)"] -->|fetch_prices.py| P[prices.csv]
    C["generate_synthetic.py<br/>(fixed seed)"] --> H[households.csv]
    C --> PL[plots.csv]
    C --> PE[pest_alerts.csv]
    R --> DS["DataStore<br/>(data.py)"]
    P --> DS
    H --> DS
    PL --> DS
    PE --> DS
    DS --> T["MCP read tools"]
    DS --> G["Officer gate<br/>(shows each cited record)"]
```

---

## The 5 files

| File | Rows | Real or made up | Record ID looks like | Columns that matter |
|---|---|---|---|---|
| `rainfall.csv` | 234 | **Real**: CHIRPS v3.0 | `rain:chiredzi:2026-09-d3` | `rain_mm`, `normal_mm`, `departure_mm`, `anomaly_pct`, `source` (final or preliminary) |
| `prices.csv` | 308 | **Real**: WFP (61) + FEWS NET (247) | `price:sorghum:rutenga:2026-09` | `market`, `commodity`, `month`, `price_usd` (per kg) |
| `households.csv` | 50 | **Made up** | `hh:003` | `district`, `ward`, `members`, `has_phone`, `last_officer_visit` |
| `plots.csv` | 106 | **Made up** | `plot:003-2` | `crop`, `area_ha`, `soil`, `irrigated`, `planted_on` |
| `pest_alerts.csv` | 6 | **Made up** | `pest:chiredzi:001` | `pest`, `crops_affected`, `severity`, `reported_on` |

**Two districts:** Chiredzi (Masvingo province) and Mangwe (Matabeleland South), 25 households each.

**Every row has a `source` column** saying where it came from. The officer sees it at the gate, for example: *"CHIRPS v3.0 preliminary (Climate Hazards Center, UCSB)..."* or *"synthetic (scripts/generate_synthetic.py)"*.

---

## Rainfall (real)

- From **CHIRPS v3.0**, Africa's standard rainfall dataset: satellite images combined with weather stations.
- **One spot (pixel, about 5 km square) per district**, not a district average. That's a simplification, and it's written down.
- From **July 2023 to September 2026**, in dekads (10-day blocks).
- Each row has the **1991–2020 normal** for that dekad, so the agent can say "wetter than usual".
- **Final up to August, preliminary for September.** Preliminary data comes out fast but may change. The `source` column says which.
- **Anomaly % is left blank when the normal is under 5 mm** (the dry season), because a percentage of almost nothing is meaningless. For example, 1 mm against a 0.5 mm normal is "+100%" but means nothing. Use `departure_mm` there.
- **How it was downloaded:** the script fetches only the few bytes it needs from each map, not 5 GB of maps. The decoder was checked against CHIRPS's own files, and every land pixel matched.

## Prices (real)

- **WFP:** maize and maize meal, up to May 2026.
- **FEWS NET:** sorghum, pearl millet, groundnuts, cowpeas and maize grain, up to September 2026.
- All in **US dollars per kg**.
- **Proxy markets:** FEWS NET has no market inside Chiredzi, so **Rutenga** (in neighbouring Mwenezi) stands in. For Mangwe it's **Plumtree** (whose series stops in January 2025) and **Gwanda** (in a neighbouring district).
- Rutenga and Gwanda quote in **South African rand**, so their USD prices move with the exchange rate.
- **Retail prices**, not farm-gate. Farmers selling get less.
- **Gaps:** FEWS NET has no data at these markets for Oct–Nov 2024 or Feb–Dec 2025.

## Households, plots, pest alerts (made up)

- Created by [`scripts/generate_synthetic.py`](https://github.com/aakitech/extension-desk/blob/1ef264e/scripts/generate_synthetic.py) with a **fixed seed**, so anyone who runs it gets exactly the same data.
- **No names, no phone numbers, no contact details** anywhere. The brief disqualifies real household data used without consent.
- **Pest alerts:** 3 per district, only for early-season pests of crops actually planted in that district.

## The season assumption

The made-up plots assume **the planting rains haven't started yet** (as of 12 Oct 2026), so **only irrigated plots are planted.**

This is an **assumption, not a fact**, and the real rainfall partly disagrees: **Mangwe got 16.0 mm in late September against a 2.9 mm normal** (`rain:mangwe:2026-09-d3`, preliminary). Is that the real start, or a false start? That's exactly the question an officer faces, and the `false_start` eval checks the agent doesn't say "plant now" without a condition.

## Changed during review

The first version used **ERA5** rainfall: a weather *model*, meaning computer estimates rather than measurements. It also only had maize prices. A review comment on PR #8 asked for real measured rain and more crops. **Both were done** before merging.

Rejected sources, written up in `data/README.md`:
- **IRI Data Library:** now needs a login
- **ClimateSERV:** its numbers didn't match CHIRPS's own files (10.5 mm vs 5.2 mm for the same dekad)
- **GMB** (Grain Marketing Board): one national price per season, not a monthly series

---

## `DataStore`: the only code that reads the files

[`data.py`](https://github.com/aakitech/extension-desk/blob/1ef264e/src/extension_desk/data.py) loads the CSVs once. **Everything else reads data through it.** It only *reads*. Nothing in the project changes the data.

| Method | What it returns |
|---|---|
| `get(record_id)` | Any one record by its ID. Raises `UnknownRecord` if there's no such ID |
| `rainfall(district, start, end)` | Rain rows for a district, optionally between two dates |
| `prices(district, commodity, since)` | Price rows for a district's markets |
| `households(district)` / `household(id)` | Households |
| `plots(household_id)` | A household's plots |
| `pest_alerts(district, since)` | A district's pest alerts |

Two details worth knowing:
- **Bad dates fail loudly.** `_check_date` refuses anything that isn't a real `YYYY-MM` or `YYYY-MM-DD` date. A typo should raise an error, not quietly look like "no data".
- **Evals can swap the data folder.** The setting `EXTENSION_DESK_DATA` points the DataStore at a modified copy (a *fixture*), such as a drought. So the MCP server process reads the same changed records as the eval that started it.

---

## Say to a judge

> "Rain and prices are real public data: CHIRPS for rain, WFP and FEWS NET for prices. Households, plots and pest alerts are synthetic, from a fixed-seed script, with no names or contacts. Every row has an ID the agent must cite and a source the officer sees. Every source and every gap, like using Rutenga as a proxy market for Chiredzi, is written down in data/README.md."

## Self-check

- [ ] Name the 5 files, which are real, and roughly how many rows each has
- [ ] Explain normal, departure and anomaly with a real example
- [ ] Explain why anomaly % is blank in the dry season
- [ ] Explain the proxy-market gap, and why our prices are retail
- [ ] Explain the season assumption, and why the Mangwe rain challenges it
- [ ] Name 2 sources that were tried and rejected, and why

## Drill questions

1. "Is any of this real data?"
2. "Why one pixel and not a district average?"
3. "What's the difference between preliminary and final rainfall, and does the officer know which they're looking at?"
4. "Your prices are from a market in a different district. Isn't that misleading?"
5. "Why didn't you use real households?"
6. "If I run your script, do I get the same households?"
