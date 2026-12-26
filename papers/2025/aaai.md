<!-- Generated from data/papers.yaml and data/coverage.yaml by scripts/render.py. Do not edit directly. -->

# AAAI 2025

**Coverage status:** Pending

**Checked on:** 2026-12-26

**Cataloged eligible papers:** 3

**Tracks checked:** Main

**Tracks pending:** Main (partially screened: Targeted verification of three main posters. Other entries still require screening.) · Workshop (blocked: Workshop or organizer paper roster remains blocked by an access or source-availability boundary.)

**Official audit sources:** [Source 1](<https://aaai.org/conference/aaai/aaai-25/>) · [Source 2](<https://aaai.org/conference/aaai/aaai-25/main-technical-track/>) · [Source 3](<https://ojs.aaai.org/index.php/AAAI/issue/archive>) · [Source 4](<https://ojs.aaai.org/index.php/AAAI/article/view/33365>) · [Source 5](<https://aaai.org/wp-content/uploads/2025/01/AAAI-25-Friday-Poster-Session-Main-Technical-Track-Only.pdf>) · [Source 6](<https://ojs.aaai.org/index.php/AAAI/article/view/33250>) · [Source 7](<https://ojs.aaai.org/index.php/AAAI/article/view/31993>) · [Source 8](<https://aaai.org/wp-content/uploads/2025/01/AAAI-25-Saturday-Poster-Session-Main-Technical-Track-Only.pdf>) · [Source 9](<https://aaai.org/wp-content/uploads/2025/01/AAAI-25-Thursday-Poster-Session-Main-Technical-Track-Only.pdf>)

**Coverage notes:** Verified FactorGCL (Thursday, p. 2, entry 2315), AlphaForge (Friday, p. 32, entry 2415) and DHMoE (Saturday, p. 21, entry 2277) in main technical track poster schedules and proceedings. The full set of sessions, issues and workshops has not been screened.

3 verified papers curated for direct relevance to quantitative finance and asset management. Tracks are separated so main-conference, workshop, position, and affinity status remains visible.

[← Back to the main index](../../README.md)

## Main Conference (3)

### [AlphaForge: A Framework to Mine and Dynamically Combine Formulaic Alpha Factors](<https://ojs.aaai.org/index.php/AAAI/article/download/33365/35520>)

**Catalog ID:** 2025-aaai-shi-alphaforge

**Authors:** Hao Shi, Weili Song, Xinting Zhang, Jiahe Shi, Cuicui Luo, Xiang Ao, Hamid Arian, Luis Angel Seco

**Venue / year:** AAAI · 2025

**Track / presentation:** Main · Poster

**Status / verified:** Published · 2026-12-25

**Topics:** Alpha Modeling · Financial Forecasting

**Assets / frequency:** Equities

**Identifiers:** arXiv 2406.18394 · DOI 10.1609/aaai.v39i12.33365

**Focus:** AlphaForge trains a neural network to generate diverse formulas for equity signals. It then uses recent factor performance to choose signals and adjust their weights as market data arrive.

**Why it matters:** A portfolio manager must decide when to reduce the weight of a once useful signal. The authors report gains from adaptive combinations in historical CSI 300 and CSI 500 tests. Turnover and trading costs can change the value of frequent reweighting.

**Notes:** AAAI-25 main technical track, Friday poster schedule, p. 32, entry 2415. Proceedings 39(12), pp. 12524–12532. Checked the schedule, indexed proceedings excerpts, DOI record and related preprint. No independent backtest.

**Links:** [Official venue record](<https://ojs.aaai.org/index.php/AAAI/article/view/33365>) · [Paper](<https://ojs.aaai.org/index.php/AAAI/article/download/33365/35520>)

---

### [DHMoE: Diffusion Generated Hierarchical Multi-Granular Expertise for Stock Prediction](<https://ojs.aaai.org/index.php/AAAI/article/download/33250/35405>)

**Catalog ID:** 2025-aaai-chen-dhmoe

**Authors:** Weijun Chen, Yanze Wang

**Venue / year:** AAAI · 2025

**Track / presentation:** Main · Poster

**Status / verified:** Published · 2026-12-26

**Topics:** Alpha Modeling · Financial Forecasting

**Assets / frequency:** Equities

**Identifiers:** DOI 10.1609/aaai.v39i11.33250

**Focus:** DHMoE uses a diffusion model to assign parameters to specialized predictors for different sources of stock information. The model combines their forecasts into a trading signal.

**Why it matters:** An equity manager can test whether combining these signals improves stock selection. The authors report higher cumulative and risk-adjusted returns on their historical datasets. Costs and input availability at the trading decision still need checking.

**Notes:** AAAI-25 main technical track, Saturday poster schedule, p. 21, entry 2277. Proceedings 39(11), pp. 11490–11499. Checked the main poster schedule, indexed paper excerpts and publisher DOI deposit. No independent backtest.

**Links:** [Official venue record](<https://ojs.aaai.org/index.php/AAAI/article/view/33250>) · [Paper](<https://ojs.aaai.org/index.php/AAAI/article/download/33250/35405>)

---

### [FactorGCL: A Hypergraph-Based Factor Model with Temporal Residual Contrastive Learning for Stock Returns Prediction](<https://ojs.aaai.org/index.php/AAAI/article/download/31993/34148>)

**Catalog ID:** 2025-aaai-duan-factorgcl

**Authors:** Yitong Duan, Weiran Wang, Jian Li

**Venue / year:** AAAI · 2025

**Track / presentation:** Main · Poster

**Status / verified:** Published · 2026-12-26

**Topics:** Alpha Modeling · Financial Forecasting

**Assets / frequency:** Equities

**Identifiers:** arXiv 2502.05218 · DOI 10.1609/aaai.v39i1.31993

**Focus:** FactorGCL models links between stocks through known factors, then searches the remaining variation for hidden exposures. Comparing stock-specific residuals across time guides the search.

**Why it matters:** The authors report better stock return forecasts in their market tests. The residual step offers a way to check whether a new signal contributes beyond existing factors. A separate portfolio test would be needed to establish returns after costs.

**Notes:** AAAI-25 main technical track, Thursday poster schedule, p. 2, entry 2315. Proceedings 39(1), pp. 173–181. Checked the main poster schedule, indexed paper excerpts and publisher DOI deposit. No independent backtest.

**Links:** [Official venue record](<https://ojs.aaai.org/index.php/AAAI/article/view/31993>) · [Paper](<https://ojs.aaai.org/index.php/AAAI/article/download/31993/34148>)

---
