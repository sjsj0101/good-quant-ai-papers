<!-- Generated from data/papers.yaml and data/coverage.yaml by scripts/render.py. Do not edit directly. -->

# AAAI 2026

**Coverage status:** Pending

**Checked on:** 2026-12-24

**Cataloged eligible papers:** 4

**Tracks checked:** Main

**Tracks pending:** Main (partially screened: OJS technical-track article pages were partially screened, but the full AAAI-26 issue and section map was not exhaustively adjudicated.) · Workshop (blocked: Workshop or organizer paper roster remains blocked by an access or source-availability boundary.)

**Official audit sources:** [Source 1](<https://aaai.org/conference/aaai/aaai-26/>) · [Source 2](<https://aaai.org/conference/aaai/aaai-26/main-technical-track/>) · [Source 3](<https://ojs.aaai.org/index.php/AAAI/issue/archive>) · [Source 4](<https://ojs.aaai.org/index.php/AAAI/article/view/37069>) · [Source 5](<https://aaai.org/wp-content/uploads/2026/01/Main-track-oral-talks.pdf>)

**Coverage notes:** The fourth selection is main-track oral 10840, verified against the AAAI-26 oral program and conference proceedings. Other issues, sections, workshops, auxiliary programs and presentation mappings remain partially screened or unverified.

4 verified papers curated for direct relevance to quantitative finance and asset management. Tracks are separated so main-conference, workshop, position, and affinity status remains visible.

[← Back to the main index](../../README.md)

## Main Conference (4)

### [FinRpt: Dataset, Evaluation System and LLM-based Multi-agent Framework for Equity Research Report Generation](<https://ojs.aaai.org/index.php/AAAI/article/view/37014>)

**Catalog ID:** 2026-aaai-jin-finrpt

**Authors:** Song Jin, Shuqi Li, Shukun Zhang, Rui Yan

**Venue / year:** AAAI · 2026

**Track / presentation:** Main · Not Specified

**Subvenue:** AAAI Technical Track on Application Domains I

**Status / verified:** Published · 2026-08-12

**Topics:** Financial Agents · Evaluation · Alternative Data

**Assets / frequency:** Equities · Mixed

**Tasks:** equity research report generation · financial-agent evaluation

**Methods:** large language models · multi-agent systems · supervised fine-tuning · reinforcement learning

**Datasets:** FinRpt

**Identifiers:** arXiv 2511.07322 · DOI 10.1609/aaai.v40i1.37014

**Focus:** Introduces an equity-research-report benchmark, evaluation system, and LLM multi-agent framework using multiple financial data types.

**Why it matters:** Moves LLM finance evaluation toward analyst-style research artifacts that can inform equity investment decisions and recommendations.

**Links:** [Official venue record](<https://ojs.aaai.org/index.php/AAAI/article/view/37014>) · [Paper](<https://ojs.aaai.org/index.php/AAAI/article/view/37014>) · [Code](<https://github.com/jinsong8/FinRpt>) · [Project](<https://huggingface.co/datasets/jinsong8/FinRpt>)

---

### [MARS: A Meta-Adaptive Reinforcement Learning Framework for Risk-Aware Multi-Agent Portfolio Management](<https://ojs.aaai.org/index.php/AAAI/article/view/39095>)

**Catalog ID:** 2026-aaai-chen-mars

**Authors:** Jiayi Chen, Jing Li, Guiling Wang

**Venue / year:** AAAI · 2026

**Track / presentation:** Main · Not Specified

**Subvenue:** AAAI Technical Track on Machine Learning I

**Status / verified:** Published · 2026-08-12

**Topics:** Portfolio Optimization · Asset Allocation · Risk Management · Market Regimes

**Assets / frequency:** Equities

**Tasks:** portfolio management · risk-aware allocation

**Methods:** reinforcement learning · multi-agent reinforcement learning · meta-adaptive control

**Identifiers:** DOI 10.1609/aaai.v40i24.39095

**Focus:** Combines heterogeneous portfolio-management agents with a safety critic and meta-adaptive controller to trade off return and downside risk.

**Why it matters:** Puts drawdown and volatility control directly into an RL allocation framework, which is closer to asset-management deployment constraints.

**Links:** [Official venue record](<https://ojs.aaai.org/index.php/AAAI/article/view/39095>) · [Paper](<https://ojs.aaai.org/index.php/AAAI/article/view/39095>)

---

### [MetaTrader: Learning to Generalize RL Trading Policies Beyond Offline Data](<https://ojs.aaai.org/index.php/AAAI/article/view/40027>)

**Catalog ID:** 2026-aaai-yuan-metatrader

**Authors:** Haochen Yuan, Minting Pan, Yunbo Wang, Siyu Gao, Xiaokang Yang

**Venue / year:** AAAI · 2026

**Track / presentation:** Main · Not Specified

**Subvenue:** AAAI Technical Track on Machine Learning X

**Status / verified:** Published · 2026-08-12

**Topics:** Portfolio Optimization · Asset Allocation · Financial Forecasting · Risk Management

**Assets / frequency:** Equities

**Tasks:** portfolio optimization · offline reinforcement learning · stock trading

**Methods:** reinforcement learning · bilevel optimization · conservative temporal-difference learning

**Identifiers:** DOI 10.1609/aaai.v40i33.40027

**Focus:** Learns offline reinforcement-learning trading policies for sequential portfolio optimization with transformation-based conservative temporal-difference updates.

**Why it matters:** Targets the offline-to-live generalization gap that often causes backtested RL trading policies to fail under new market conditions.

**Links:** [Official venue record](<https://ojs.aaai.org/index.php/AAAI/article/view/40027>) · [Paper](<https://ojs.aaai.org/index.php/AAAI/article/view/40027>)

---

### [Navigating the Alpha Jungle: An LLM-Powered MCTS Framework for Formulaic Alpha Factor Mining](<https://ojs.aaai.org/index.php/AAAI/article/download/37069/41031>)

**Catalog ID:** 2026-aaai-shi-alpha-jungle

**Authors:** Yu Shi, Yitong Duan, Jian Li

**Venue / year:** AAAI · 2026

**Track / presentation:** Main · Oral

**Status / verified:** Published · 2026-12-24

**Topics:** Alpha Modeling · Financial Forecasting

**Assets / frequency:** Equities

**Identifiers:** arXiv 2505.11122 · DOI 10.1609/aaai.v40i2.37069

**Focus:** A language model proposes stock signal formulas while Monte Carlo tree search uses backtest feedback to decide which expressions to refine. The search discourages repeated formula fragments to diversify the signals considered for a strategy.

**Why it matters:** The method changes which signals enter an equity strategy. The authors report stronger prediction and trading performance in historical tests. Repeated selection on backtests makes evaluation on untouched periods important.

**Notes:** AAAI-26 main-track oral list, paper 10840, p. 25. Proceedings 40(2), pp. 997–1005. The published paper links arXiv:2505.11122 as an extended version with a shorter title. Checked the program, indexed proceedings text, DOI record and author abstract. No independent backtest.

**Links:** [Official venue record](<https://ojs.aaai.org/index.php/AAAI/article/view/37069>) · [Paper](<https://ojs.aaai.org/index.php/AAAI/article/download/37069/41031>)

---
