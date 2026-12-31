# Wingspan AI — 546-Bird Tier List (Early vs Total Value)

Live interactive mobile & desktop tier list (with built-in Model Switcher & Rank Deltas): **https://propitpepper.github.io/wingspan-tierlist/**

## Latest Champion Tier List (Default)

- **Model:** **`Condor Direct (v15.34.1003 · 554M s60, 8.38M Decoupled-V3) + ValueNetV3-9M-245k-ep2`**
- **Provenance:** Actor SHA-256 `89dd914669f5c752...` · ValueNet SHA-256 `5d55c506593c6315...` · Generated `2026-12-31`
- **Verified Strength:** Next-Gen Champion v15.34.1003: +18.68 Elo Direct-K0 (103.81 avg vs W30 in 556M) · 8.38M Decoupled-V3 + ValueNetV3-9M-245k-ep2
- **Dataset:** **65,536 pure champion mirror seat-games** (`32,768` complete 1v1 greedy mirrors, disjoint seeds `[561000000, 561032768)`) paired with **`ValueNetV3-9M-245k-ep2`** neural valuation on every Opening Hand & Round-2 Board (`oceania-steam-v15-ravens-r2`)
- **Mirror Baseline:** avg score **`102.88`** · win rate `49.65%` (Seat 0 `49.97%` / Seat 1 `49.33%`) · `>=115`: `12.97%` · `>=120`: **`5.96%`** · `>=130`: **`1.05%`**
- **Offline Phone PDF (Latest):** [wingspan-tierlist-mobile.pdf](./wingspan-tierlist-mobile.pdf)

## Stored Tier List Archive (All AI Generations)

All historical and current tier lists are preserved in [`archive/`](./archive/) with explicit model attribution and machine-readable [`archive/manifest.json`](./archive/manifest.json), and can be compared interactively via the top-bar **Model Switcher**.

| Tier List Model | Ruleset | Seat-Games | Avg Score (≥120%) | SHA-256 (Actor / ValueNet) | Date | Downloads |
|---|---|---:|---:|---|---|---|
| **Condor Direct (v15.34.1003 · 554M s60) + ValueNetV3-9M** (Latest · v15) | `oceania-steam-v15-ravens-r2` | 65,536 | 102.88 (5.96%) | `89dd914669` / `5d55c50659` | 2026-12-31 | [JSON](./archive/condor_v15_34_1003/bird_tierlist.json) · [MD](./archive/condor_v15_34_1003/bird_tierlist.md) · [HTML](./archive/condor_v15_34_1003/index.html) · [PDF](./archive/condor_v15_34_1003/wingspan-tierlist-mobile.pdf) |
| **w29f_1000 + ValueNetV3** (Archive · v13) | `oceania-steam-v13-ravens-r2` | 65,536 | 102.32 (5.17%) | `8e74ecd4a9` / `aab0af7d10` | 2026-12-26 | [JSON](./archive/w29f_vn3/bird_tierlist.json) · [MD](./archive/w29f_vn3/bird_tierlist.md) · [HTML](./archive/w29f_vn3/index.html) · [PDF](./archive/w29f_vn3/wingspan-tierlist-mobile.pdf) |
| **w28_1000 / w26_1000 Mirror Self-Play** (Archive · v13) | `oceania-steam-v13-ravens-r2` | 73,728 | 101.67 (—) | — | 2026-12-25 | [JSON](./archive/w28_1000/bird_tierlist.json) · [MD](./archive/w28_1000/bird_tierlist.md) · [HTML](./archive/w28_1000/index.html) · [PDF](./archive/w28_1000/wingspan-tierlist-mobile.pdf) |

## Methodology

- **Early Value (0–100, mean 50, SD 15):** 30% unbiased Opening-Hand Win Lift (pure RCT of being dealt the bird in your opening 5), 15% ValueNetV3 Opening Neural Eval, 15% Opening Margin, 20% Setup Keep & R1 Play Priority, 20% Round-2 Board Empirical + Neural Performance.
- **Total Value (0–100, mean 50, SD 15):** 30% Empirical-Bayes Final-Board Win Rate (exact terminal R4 board), 20% Final Margin, 25% AI Demand (`Hand→Board%` + Play Rate), 15% Opening-Hand Win Lift, 10% ValueNetV3 Neural Valuation.
- **Tier Cutoffs (`z`-score):** `S+` (`z ≥ 2.15`, `82.3+`) · `S` (`1.35`, `70.3+`) · `A` (`0.65`, `59.8+`) · `B` (`-0.10`, `48.5+`) · `C` (`-0.80`, `38.0+`) · `D` (`-1.45`, `28.3+`) · `F` (`< -1.45`).
