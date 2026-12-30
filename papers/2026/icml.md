<!-- Generated from data/papers.yaml and data/coverage.yaml by scripts/render.py. Do not edit directly. -->

# ICML 2026

**Coverage status:** Pending

**Checked on:** 2026-12-30

**Cataloged eligible papers:** 23

**Tracks checked:** Main · Workshop · Position

**Tracks pending:** Main (partially screened: Publication records checked for 15 cataloged main papers. The full roster has not been re-audited.) · Workshop (partially screened: Workshop or organizer paper roster was partially screened but still has unresolved paper-level artifacts.) · Position (partially screened: Position-paper roster was partially screened but still has unresolved paper-level artifacts.) · Affinity (source mapped: Affinity-event or poster roster was source-mapped but not fully screened at paper level.)

**Official audit sources:** [Source 1](<https://icml.cc/Downloads/2026>) · [Source 2](<https://icml.cc/virtual/2026/papers.html>) · [Source 3](<https://icml.cc/virtual/2026/events/workshop>) · [Source 4](<https://icml.cc/virtual/2026/affinity_events>) · [Source 5](<https://icml.cc/virtual/2026/events/2026-Expo>) · [Source 6](<https://proceedings.mlr.press/v306/ma26m.html>) · [Source 7](<https://proceedings.mlr.press/v306/hwang26j.html>) · [Source 8](<https://proceedings.mlr.press/v306/jeon26a.html>) · [Source 9](<https://proceedings.mlr.press/v306/yao26s.html>) · [Source 10](<https://proceedings.mlr.press/v306/jajal26a.html>) · [Source 11](<https://proceedings.mlr.press/v306/chen26ds.html>) · [Source 12](<https://proceedings.mlr.press/v306/piao26b.html>) · [Source 13](<https://proceedings.mlr.press/v306/pimparkhede26a.html>) · [Source 14](<https://proceedings.mlr.press/v306/della-vecchia26a.html>) · [Source 15](<https://proceedings.mlr.press/v306/pachebat26a.html>) · [Source 16](<https://proceedings.mlr.press/v306/linghu26b.html>) · [Source 17](<https://proceedings.mlr.press/v306/yan26m.html>) · [Source 18](<https://proceedings.mlr.press/v306/ohnemus26a.html>) · [Source 19](<https://proceedings.mlr.press/v306/kong26i.html>) · [Source 20](<https://icml.cc/virtual/2026/poster/65178>) · [Source 21](<https://proceedings.mlr.press/v306/song26l.html>) · [Source 22](<https://icml.cc/virtual/2026/poster/65946>) · [Source 23](<https://proceedings.mlr.press/v306/guo26ah.html>)

**Coverage notes:** A targeted recheck found two additional main papers with portfolio evaluations, The Label Horizon Paradox and BizFinBench.v2. The lower bound is now 23 papers, comprising 15 main, one Position and seven workshop papers. All main and Position entries have PMLR records. Earlier screening of the main roster missed eligible papers. A complete recheck and the previously identified gaps in 40 workshop rosters and affinity events remain open.

23 verified papers curated for direct relevance to quantitative finance and asset management. Tracks are separated so main-conference, workshop, position, and affinity status remains visible.

[← Back to the main index](../../README.md)

## Main Conference (15)

### [A Linearly Convergent Proximal Subgradient Algorithm for Sparse Portfolio Optimization with Transaction Cost](<https://proceedings.mlr.press/v306/yao26s.html>)

**Catalog ID:** 2026-icml-yao-linearly-convergent-proximal

**Authors:** Xiaoting Yao, Na Zhang

**Venue / year:** ICML · 2026

**Track / presentation:** Main · Poster

**Status / verified:** Published · 2026-12-28

**Topics:** Portfolio Optimization · Asset Allocation · Risk Management

**Assets / frequency:** Not specified

**Identifiers:** OpenReview yZAo4TPqhE

**Focus:** Solves transaction-cost-aware sparse online portfolios through a difference-of-convex reformulation and proximal updates.

**Why it matters:** Adds a convergence-backed route to controlling both turnover costs and the number of active positions.

**Notes:** Published in PMLR 306, pp. 147788–147811. Earlier version: https://openreview.net/forum?id=yZAo4TPqhE

**Links:** [Official venue record](<https://icml.cc/virtual/2026/poster/60601>) · [Paper](<https://proceedings.mlr.press/v306/yao26s.html>)

---

### [A Penalty Approach For Differentiation Through Black-box Quadratic Programming Solvers](<https://proceedings.mlr.press/v306/linghu26b.html>)

**Catalog ID:** 2026-icml-linghu-penalty-black-box-qp

**Authors:** Yuxuan Linghu, Zhiyuan Liu, Qi Deng

**Venue / year:** ICML · 2026

**Track / presentation:** Main · Poster

**Status / verified:** Published · 2026-12-28

**Topics:** Portfolio Optimization · Asset Allocation · Evaluation

**Assets / frequency:** Not specified

**Tasks:** multi-period portfolio optimization

**Identifiers:** arXiv 2602.14154

**Focus:** Differentiates through black-box quadratic-program solvers using a smooth penalty surrogate and evaluates the method on multi-period portfolio optimization.

**Why it matters:** Connects solver-agnostic differentiation to a real portfolio decision while avoiding solver-specific KKT differentiation.

**Notes:** Published in PMLR 306, pp. 75262–75277. Earlier version: https://arxiv.org/abs/2602.14154

**Links:** [Official venue record](<https://icml.cc/virtual/2026/poster/66543>) · [Paper](<https://proceedings.mlr.press/v306/linghu26b.html>)

---

### [Adversarially Robust Control of Conditional Value-at-Risk via Rockafellar-Uryasev Conformal Inference](<https://proceedings.mlr.press/v306/chen26ds.html>)

**Catalog ID:** 2026-icml-chen-adversarially-robust-cvar

**Authors:** Catherine Chen, Jingyan Shen, Zhun Deng, Lihua Lei

**Venue / year:** ICML · 2026

**Track / presentation:** Main · Poster

**Status / verified:** Published · 2026-12-28

**Topics:** Risk Management · Evaluation

**Assets / frequency:** Not specified

**Identifiers:** OpenReview Vhesstbfg6

**Focus:** The paper links online learning with the Rockafellar-Uryasev representation of conditional value-at-risk to track tail losses under changing or adversarial conditions.

**Why it matters:** Offers tail-risk safeguards for adaptive portfolio decisions without assuming a stationary return process.

**Notes:** Published in PMLR 306, pp. 16581–16608. The proceedings record and published PDF list Zhun Deng as third author. The ICML poster lists Xinyu Yang. The poster and proceedings use Rockafellar-Uryasev in the title, previously cataloged with Kelly. Earlier version: https://openreview.net/forum?id=Vhesstbfg6

**Links:** [Official venue record](<https://icml.cc/virtual/2026/poster/63594>) · [Paper](<https://proceedings.mlr.press/v306/chen26ds.html>)

---

### [BizFinBench.v2: Towards Reliable LLMs in Finance via Real-User Data and Offline/Online Bilingual Evaluation](<https://proceedings.mlr.press/v306/guo26ah.html>)

**Catalog ID:** 2026-icml-guo-bizfinbench

**Authors:** Xin Guo, Rongjunchen Zhang, Guilong Lu, Xuntao Guo, Jia Shuai, Zhi Yang, Liwen Zhang

**Venue / year:** ICML · 2026

**Track / presentation:** Main · Poster

**Status / verified:** Published · 2026-12-30

**Topics:** Asset Allocation · Financial Forecasting · Evaluation

**Assets / frequency:** Not specified

**Identifiers:** OpenReview 8cQGYH64R2

**Focus:** BizFinBench.v2 pairs offline financial questions with online stock prediction and portfolio allocation tasks. The authors compare simulated portfolio returns, drawdowns and risk-adjusted performance across models and baselines.

**Why it matters:** The allocation task tests how model choices change holdings and losses. Results depend on the evaluation window and the permitted trades.

**Notes:** Published in PMLR 306, pp. 38642–38676. Checked the ICML poster record and selected results on PDF pages 4–8. No independent backtest.

**Links:** [Official venue record](<https://icml.cc/virtual/2026/poster/65946>) · [Paper](<https://proceedings.mlr.press/v306/guo26ah.html>) · [Code](<https://github.com/HiThink-Research/BizFinBench.v2>)

---

### [Decision-focused Sparse Tangent Portfolio Optimization](<https://proceedings.mlr.press/v306/jeon26a.html>)

**Catalog ID:** 2026-icml-jeon-decision-focused-sparse-tangent

**Authors:** Haeun Jeon, Seunghoon Choi, Hyunglip Bae, Yongjae Lee, Woo Chang Kim

**Venue / year:** ICML · 2026

**Track / presentation:** Main · Poster

**Status / verified:** Published · 2026-12-28

**Topics:** Asset Allocation · Portfolio Optimization

**Assets / frequency:** Equities

**Identifiers:** OpenReview KV7XHF0IbK

**Focus:** Trains a return model through differentiable asset selection and sparse tangency-portfolio reoptimization.

**Why it matters:** Targets risk-adjusted portfolio quality under a fixed holding budget rather than forecast accuracy in isolation.

**Notes:** Published in PMLR 306, pp. 51108–51125. Earlier version: https://openreview.net/forum?id=KV7XHF0IbK

**Links:** [Official venue record](<https://icml.cc/virtual/2026/poster/64722>) · [Paper](<https://proceedings.mlr.press/v306/jeon26a.html>)

---

### [Design Linear Constrained Neural Layers with Implicit Convex Optimization](<https://proceedings.mlr.press/v306/yan26m.html>)

**Catalog ID:** 2026-icml-yan-linear-constrained-neural-layers

**Authors:** Junchi Yan, Jiaxi Liu, Yihui Tu, Fangyuan Zhou, Wenzheng Pan, Zhongteng Gui, Liangliang Shi

**Venue / year:** ICML · 2026

**Track / presentation:** Main · Poster

**Status / verified:** Published · 2026-12-28

**Topics:** Asset Allocation · Portfolio Optimization · Evaluation

**Assets / frequency:** Not specified

**Tasks:** portfolio allocation with discrete constraints

**Identifiers:** OpenReview 85vAL51Gmu

**Focus:** Enforces general linear constraints through implicit convex neural layers and evaluates the resulting constrained predictor on real portfolio allocation.

**Why it matters:** Lets neural systems honor hard portfolio-allocation constraints through a differentiable optimization layer.

**Notes:** Published in PMLR 306, pp. 143861–143885. The author order follows the published PDF and proceedings record. Earlier version: https://openreview.net/forum?id=85vAL51Gmu

**Links:** [Official venue record](<https://icml.cc/virtual/2026/poster/64648>) · [Paper](<https://proceedings.mlr.press/v306/yan26m.html>)

---

### [Error Propagation in Dynamic Programming: From Stochastic Control to American Option Pricing](<https://proceedings.mlr.press/v306/della-vecchia26a.html>)

**Catalog ID:** 2026-icml-della-vecchia-error-propagation

**Authors:** Andrea Della Vecchia, Damir Filipovic

**Venue / year:** ICML · 2026

**Track / presentation:** Main · Poster

**Status / verified:** Published · 2026-12-28

**Topics:** Derivatives

**Assets / frequency:** Not Applicable

**Tasks:** American option pricing

**Focus:** Analyzes how approximation errors accumulate through dynamic programs, including learned American-option valuation schemes.

**Why it matters:** Clarifies when local model errors remain controlled in sequential pricing and exercise decisions.

**Notes:** Published in PMLR 306, pp. 23637–23652.

**Links:** [Official venue record](<https://icml.cc/virtual/2026/poster/65273>) · [Paper](<https://proceedings.mlr.press/v306/della-vecchia26a.html>)

---

### [Evolving Quantitative Reasoning through Self-Play in Digital Twin Markets](<https://proceedings.mlr.press/v306/ma26m.html>)

**Catalog ID:** 2026-icml-ma-decoupledmarket

**Authors:** Tianmi Ma, Wenxin Huang, Jiawei Du, Lin Li, Xian Zhong, Joey Tianyi Zhou

**Venue / year:** ICML · 2026

**Track / presentation:** Main · Not Specified

**Status / verified:** Published · 2026-11-20

**Topics:** Financial Agents · Market Simulation · Evaluation

**Assets / frequency:** Not specified

**Identifiers:** OpenReview j4SxlIyvRg

**Focus:** Separates an LLM trading agent’s planning from numerical execution, constructing explicit tools and refining strategies through self-play in the DecoupledMarket simulator.

**Why it matters:** Provides a controlled setting for comparing trading-agent strategies and quantitative tool use; simulated strategy feedback does not establish live-market profitability or robustness outside the tested market.

**Notes:** PMLR 306:84428–84445 confirms ICML 2026 proceedings identity and six authors; the official ICML Downloads index corroborates the title. Content checked against the official abstract and author repository README only. Code subdirectory is linked by the author README, not executed. The shared repository also hosts a different EMNLP 2025 study; these works are not merged. OpenReview forum ID comes from PMLR, but that page requested browser verification and was not used as acceptance proof. This targeted addition does not complete current venue-year coverage.

**Links:** [Official venue record](<https://proceedings.mlr.press/v306/ma26m.html>) · [Paper](<https://proceedings.mlr.press/v306/ma26m.html>) · [Code](<https://github.com/MTMQuantAI/Agent-Trading-Arena/tree/main/decoupledmarket>)

---

### [Global Merger-Arbitrage Forecasting with Language Models](<https://proceedings.mlr.press/v306/jajal26a.html>)

**Catalog ID:** 2026-icml-jajal-global-merger-arbitrage

**Authors:** Hinal Jajal, Michał Mucha, Charles Sweat, Chris Pulman, Charlie Flanagan, Peter Anderson

**Venue / year:** ICML · 2026

**Track / presentation:** Main · Poster

**Status / verified:** Published · 2026-12-28

**Topics:** Alpha Modeling · Evaluation

**Assets / frequency:** Not specified

**Focus:** Predicts announced merger outcomes for global merger-arbitrage selection and scores deal-closing probabilities with P&amp;L-weighted Brier loss.

**Why it matters:** Aligns language-model probability forecasts with the economic impact of concrete merger-arbitrage decisions across more than 400 deals.

**Notes:** Published in PMLR 306, pp. 50490–50514.

**Links:** [Official venue record](<https://icml.cc/virtual/2026/poster/60833>) · [Paper](<https://proceedings.mlr.press/v306/jajal26a.html>)

---

### [Learning the ESG Geometry with Domain Aware Language Models](<https://proceedings.mlr.press/v306/pimparkhede26a.html>)

**Catalog ID:** 2026-icml-pimparkhede-learning-esg-geometry

**Authors:** Kunal Pradeep Pimparkhede, Chirayu Chaurasia, Jatin Roy, Mahesh Mohan M R

**Venue / year:** ICML · 2026

**Track / presentation:** Main · Poster

**Status / verified:** Published · 2026-12-28

**Topics:** Alternative Data · Asset Allocation · Alpha Modeling

**Assets / frequency:** Not specified

**Tasks:** asset selection · portfolio rebalancing

**Focus:** Learns domain-aware ESG representations and uses latent-space search for asset selection and downstream portfolio rebalancing.

**Why it matters:** Connects unstructured sustainability information to explicit security-selection and portfolio-rebalancing decisions.

**Notes:** Published in PMLR 306, pp. 98827–98844. Author names follow the published PDF and proceedings record.

**Links:** [Official venue record](<https://icml.cc/virtual/2026/poster/65502>) · [Paper](<https://proceedings.mlr.press/v306/pimparkhede26a.html>)

---

### [Loss-Aware Distributionally Robust Optimization via Trainable Optimal Transport Ambiguity Sets](<https://proceedings.mlr.press/v306/ohnemus26a.html>)

**Catalog ID:** 2026-icml-ohnemus-loss-aware-dro

**Authors:** Jonas Ohnemus, Marta Fochesato, Riccardo Zuliani, John Lygeros

**Venue / year:** ICML · 2026

**Track / presentation:** Main · Poster

**Status / verified:** Published · 2026-12-28

**Topics:** Portfolio Optimization · Risk Management · Evaluation

**Assets / frequency:** Not specified

**Tasks:** robust portfolio optimization

**Identifiers:** arXiv 2509.12689

**Focus:** Learns loss-aware optimal-transport ambiguity sets end to end and tests whether they reduce conservatism in robust portfolio optimization.

**Why it matters:** Targets less conservative distributionally robust portfolio decisions by learning ambiguity sets for the downstream loss.

**Notes:** Published in PMLR 306, pp. 94344–94382. Earlier version: https://arxiv.org/abs/2509.12689

**Links:** [Official venue record](<https://icml.cc/virtual/2026/poster/64772>) · [Paper](<https://proceedings.mlr.press/v306/ohnemus26a.html>)

---

### [MarketSim: Simulating Stock Markets with Large-Scale Generative Agents](<https://proceedings.mlr.press/v306/piao26b.html>)

**Catalog ID:** 2026-icml-piao-marketsim-generative-agents

**Authors:** Jinghua Piao, Zhentao Liu, Cheng Huang, Jiarui Huang, Songwei Li, Ranran Wang, Yong Li

**Venue / year:** ICML · 2026

**Track / presentation:** Main · Poster

**Status / verified:** Published · 2026-12-28

**Topics:** Market Simulation · Synthetic Data · Financial Agents

**Assets / frequency:** Equities · Tick

**Tasks:** continuous-double-auction market simulation · synthetic high-frequency market dynamics

**Identifiers:** OpenReview EzpJxPDqXB

**Focus:** Simulates stock-market dynamics through a large population of generative agents with heterogeneous behaviors.

**Why it matters:** Creates an experimental environment for studying emergent market outcomes and stress scenarios before live deployment.

**Notes:** Published in PMLR 306, pp. 98730–98777. Author names follow the published PDF and proceedings record. Earlier version: https://openreview.net/forum?id=EzpJxPDqXB

**Links:** [Official venue record](<https://icml.cc/virtual/2026/poster/65297>) · [Paper](<https://proceedings.mlr.press/v306/piao26b.html>)

---

### [Signature-Informed Transformer for Asset Allocation](<https://proceedings.mlr.press/v306/hwang26j.html>)

**Catalog ID:** 2026-icml-hwang-signature-informed-transformer

**Authors:** Yoontae Hwang, Stefan Zohren

**Venue / year:** ICML · 2026

**Track / presentation:** Main · Poster

**Status / verified:** Published · 2026-12-28

**Topics:** Asset Allocation · Portfolio Optimization · Risk Management

**Assets / frequency:** Not specified

**Identifiers:** OpenReview eBM5ALLJNx

**Focus:** Learns multi-asset allocations end to end using path-signature features and a downside-risk objective.

**Why it matters:** Connects market-path geometry directly to portfolio decisions instead of optimizing an intermediate forecast loss.

**Notes:** Published in PMLR 306, pp. 49209–49232. Earlier version: https://openreview.net/forum?id=eBM5ALLJNx

**Links:** [Official venue record](<https://icml.cc/virtual/2026/poster/62694>) · [Paper](<https://proceedings.mlr.press/v306/hwang26j.html>)

---

### [Tail Annealing for Heavy-Tailed Flow Matching](<https://proceedings.mlr.press/v306/pachebat26a.html>)

**Catalog ID:** 2026-icml-pachebat-tail-annealing

**Authors:** Jean Pachebat

**Venue / year:** ICML · 2026

**Track / presentation:** Main · Poster

**Status / verified:** Published · 2026-12-28

**Topics:** Synthetic Data · Risk Management · Evaluation

**Assets / frequency:** Equities

**Tasks:** extreme-quantile estimation · CVaR99 estimation

**Methods:** tail-annealed flow matching

**Datasets:** Fama–French factors

**Identifiers:** arXiv 2605.20068

**Focus:** Evaluates extreme-tail and CVaR99 fidelity on controlled heavy-tailed benchmarks, then validates generation on real Fama–French equity-factor returns.

**Why it matters:** Combining CVaR99 fidelity with Fama–French validation makes the generator directly relevant to tail-sensitive market-risk scenario analysis.

**Notes:** Published in PMLR 306, pp. 95461–95478. Earlier version: https://arxiv.org/abs/2605.20068

**Links:** [Official venue record](<https://icml.cc/virtual/2026/poster/60665>) · [Paper](<https://proceedings.mlr.press/v306/pachebat26a.html>)

---

### [The Label Horizon Paradox: Rethinking Supervision Targets in Financial Forecasting](<https://proceedings.mlr.press/v306/song26l.html>)

**Catalog ID:** 2026-icml-song-label-horizon

**Authors:** Chen-Hui Song, Shuoling Liu, Liyuan Chen

**Venue / year:** ICML · 2026

**Track / presentation:** Main · Poster

**Status / verified:** Published · 2026-12-30

**Topics:** Alpha Modeling · Financial Forecasting · Evaluation

**Assets / frequency:** Not specified

**Identifiers:** OpenReview G43CIfmmxh

**Focus:** The authors learn a training horizon for return prediction while keeping the investment horizon fixed. They report improvements in stock rankings and simulated portfolio performance in the markets tested.

**Why it matters:** The choice of training label affects which stocks enter a portfolio. The reported returns and Sharpe ratios depend on the market sample and simulation rules.

**Notes:** Published in PMLR 306, pp. 114700–114729. Checked the ICML poster record and selected results on PDF pages 7–8. No independent backtest.

**Links:** [Official venue record](<https://icml.cc/virtual/2026/poster/65178>) · [Paper](<https://proceedings.mlr.press/v306/song26l.html>) · [Code](<https://github.com/Chenhui-Song/label-horizon-paradox>)

---

## Position Papers (1)

### [Position: Evaluating LLMs in Finance Requires Explicit Bias Consideration](<https://proceedings.mlr.press/v306/kong26i.html>)

**Catalog ID:** 2026-icml-kong-evaluating-finance-bias

**Authors:** Yaxuan Kong, Hoyoung Lee, Yoontae Hwang, Alejandro Lopez-Lira, Bradford Levy, Dhagash Mehta, Qingsong Wen, Chanyeol Choi, Yongjae Lee, Stefan Zohren

**Venue / year:** ICML · 2026

**Track / presentation:** Position · Poster

**Status / verified:** Published · 2026-12-28

**Topics:** Evaluation · Financial Agents

**Assets / frequency:** Not Applicable

**Focus:** Argues that finance LLM evaluation must explicitly control look-ahead, survivorship, and trading-cost biases.

**Why it matters:** Point-in-time universes and realistic trading frictions determine whether reported forecasting and investment performance is valid.

**Notes:** Published in PMLR 306, pp. 171089–171110.

**Links:** [Official venue record](<https://icml.cc/virtual/2026/poster/67204>) · [Paper](<https://proceedings.mlr.press/v306/kong26i.html>)

---

## Workshops (7)

### [Behavioral Proxy Conditioning for Financial Stress Scenario Generation with a Pretrained Diffusion Model](<https://openreview.net/forum?id=xrwkOUb8kp>)

**Catalog ID:** 2026-icml-kuular-behavioral-proxy-conditioning

**Authors:** Elena Kuular, Junsuk Choe

**Venue / year:** ICML · 2026

**Track / presentation:** Workshop · Poster

**Subvenue:** Foundation Models for Structured Data

**Status / verified:** Accepted · 2026-07-12

**Topics:** Synthetic Data · Risk Management · Market Simulation

**Assets / frequency:** Not specified

**Tasks:** financial stress-scenario generation

**Identifiers:** OpenReview xrwkOUb8kp

**Focus:** Conditions a pretrained diffusion model on behavioral proxies to generate financially meaningful stress scenarios.

**Why it matters:** Expands scenario design beyond historical replay while retaining interpretable links to stressed market behavior.

**Notes:** 2nd ICML Workshop on Foundation Models for Structured Data (FMSD 2026); non-archival workshop paper.

**Links:** [Official venue record](<https://openreview.net/forum?id=xrwkOUb8kp>) · [Paper](<https://openreview.net/forum?id=xrwkOUb8kp>)

---

### [Forecast-to-Trade: Hierarchical Reinforcement Learning for Decision-Aware Financial Forecasting](<https://openreview.net/forum?id=pTiRAPtDzK>)

**Catalog ID:** 2026-icml-zhao-forecast-to-trade

**Authors:** Zijie Zhao, Roy E. Welsch

**Venue / year:** ICML · 2026

**Track / presentation:** Workshop · Spotlight

**Subvenue:** Forecasting as a New Frontier of Intelligence

**Status / verified:** Accepted · 2026-07-12

**Topics:** Financial Forecasting · Asset Allocation · Portfolio Optimization · Financial Agents

**Assets / frequency:** Equities · Daily

**Tasks:** directional asset selection · constrained portfolio rebalancing

**Identifiers:** OpenReview pTiRAPtDzK

**Focus:** Separates directional asset selection from constrained portfolio weighting in a hierarchical reinforcement-learning trader.

**Why it matters:** Evaluates forecasts through implementable rebalancing decisions that account for turnover, downside risk, and trading costs.

**Notes:** Forecast@ICML26, the ICML 2026 Workshop on Forecasting as a New Frontier of Intelligence; non-archival workshop paper.

**Links:** [Official venue record](<https://openreview.net/forum?id=pTiRAPtDzK>) · [Paper](<https://openreview.net/forum?id=pTiRAPtDzK>)

---

### [Leakage-Aware Benchmarking of LLM Forecasting: Real-Time Nowcasts as the Decision-Time Input for Macro Factor Ranking](<https://arxiv.org/abs/2606.22719>)

**Catalog ID:** 2026-icml-guan-leakage-aware-benchmarking

**Authors:** Mao Guan, Qian Chen

**Venue / year:** ICML · 2026

**Track / presentation:** Workshop · Poster

**Subvenue:** Forecasting as a New Frontier of Intelligence

**Status / verified:** Accepted · 2026-07-12

**Topics:** Factor Investing · Financial Forecasting · Evaluation

**Assets / frequency:** Equities

**Tasks:** equity factor ranking · leakage-aware backtesting

**Identifiers:** arXiv 2606.22719 · OpenReview mi8QiWomm3

**Focus:** Benchmarks macro-conditioned equity-factor ranking using only data and nowcasts available at each historical decision time.

**Why it matters:** Separates genuine forecasting value from publication-lag leakage in investment backtests.

**Notes:** ICML 2026 Workshop on Forecasting as a New Frontier of Intelligence; non-archival workshop paper.

**Links:** [Official venue record](<https://openreview.net/forum?id=mi8QiWomm3>) · [Paper](<https://arxiv.org/abs/2606.22719>)

---

### [Learning to Trade Like an Expert: Cognitive Fine-Tuning for Stable Financial Reasoning in Language Models](<https://arxiv.org/abs/2604.16862>)

**Catalog ID:** 2026-icml-pan-learning-to-trade-expert

**Authors:** Yuchen Pan, Soung Chang Liew

**Venue / year:** ICML · 2026

**Track / presentation:** Workshop · Poster

**Subvenue:** Foundations of Deep Generative Models: Understanding Memorization, Generalization, and Reasoning

**Status / verified:** Accepted · 2026-07-12

**Topics:** Financial Agents · Evaluation

**Assets / frequency:** Not specified

**Tasks:** chronological trading simulation · risk-aware trading-agent evaluation

**Identifiers:** arXiv 2604.16862 · OpenReview 01bO7bdq4e

**Focus:** Fine-tunes open language models on structured financial reasoning examples and evaluates transfer to chronological trading simulations.

**Why it matters:** Tests whether explicit decision reasoning produces more stable trading behavior across market regimes.

**Notes:** FoGen 2026, the ICML Workshop on Foundations of Deep Generative Models: Understanding Memorization, Generalization, and Reasoning; non-archival workshop paper.

**Links:** [Official venue record](<https://openreview.net/forum?id=01bO7bdq4e>) · [Paper](<https://arxiv.org/abs/2604.16862>)

---

### [Mechanism-Inspired Aggregation for Multi-Agent Alpha Discovery: Optimizing Agent Distributions in Heterogeneous LLM Markets](<https://openreview.net/forum?id=mbstEcHW0R>)

**Catalog ID:** 2026-icml-kumar-mechanism-inspired-aggregation

**Authors:** Ajitabh Kumar

**Venue / year:** ICML · 2026

**Track / presentation:** Workshop · Poster

**Subvenue:** New Frontiers in Game-Theoretic Learning

**Status / verified:** Accepted · 2026-07-12

**Topics:** Alpha Modeling · Financial Agents

**Assets / frequency:** Equities · Daily

**Tasks:** stock selection · alpha ranking

**Identifiers:** OpenReview mbstEcHW0R

**Focus:** Aggregates heterogeneous language-model agents by optimizing their population mix for multi-agent alpha discovery.

**Why it matters:** Treats agent diversity and weighting as part of the investment signal design rather than relying on simple voting.

**Notes:** ICML 2026 NExT-Game Workshop; non-archival workshop paper. The organizer roster used an earlier Mechanism Design title; this record preserves the revised OpenReview title.

**Links:** [Official venue record](<https://openreview.net/forum?id=mbstEcHW0R>) · [Paper](<https://openreview.net/forum?id=mbstEcHW0R>)

---

### [Reflexivity as Prompt: Does Awareness of Self-Reinforcing Market Dynamics Improve LLMs as Financial Market Forecasters?](<https://arxiv.org/abs/2606.00061>)

**Catalog ID:** 2026-icml-park-reflexivity-as-prompt

**Authors:** Eugene W Park

**Venue / year:** ICML · 2026

**Track / presentation:** Workshop · Poster

**Subvenue:** Forecasting as a New Frontier of Intelligence

**Status / verified:** Accepted · 2026-07-12

**Topics:** Financial Forecasting · Market Regimes · Evaluation

**Assets / frequency:** Multi Asset

**Tasks:** long/cash strategy evaluation

**Identifiers:** arXiv 2606.00061 · OpenReview cqnuY2xFQl

**Focus:** Tests whether reflexivity-aware prompts improve market forecasts and evaluates an implied long/cash strategy across historical boom-bust episodes.

**Why it matters:** Connects mechanism-aware forecasts to an economic strategy test through the implied strategy's Sharpe ratio.

**Notes:** ICML 2026 Workshop on Forecasting as a New Frontier of Intelligence; non-archival workshop paper. The accepted display uses Eugene W Park, while the later public arXiv record uses Eugene Park.

**Links:** [Official venue record](<https://openreview.net/forum?id=cqnuY2xFQl>) · [Paper](<https://arxiv.org/abs/2606.00061>)

---

### [TradeFM: A Generative Foundation Model for Trade-flow and Market Microstructure](<https://openreview.net/forum?id=anK6dppdfa>)

**Catalog ID:** 2026-icml-sood-tradefm

**Authors:** Srijan Sood, Maxime Kawawa-Beaudan, Daniel Borrajo, Manuela Veloso

**Venue / year:** ICML · 2026

**Track / presentation:** Workshop · Poster

**Subvenue:** Foundation Models for Structured Data

**Status / verified:** Accepted · 2026-07-12

**Topics:** Market Microstructure · Market Simulation · Synthetic Data

**Assets / frequency:** Equities · Tick

**Tasks:** generative trade-flow modeling · synthetic market-data generation

**Identifiers:** arXiv 2602.23784 · OpenReview anK6dppdfa

**Focus:** Trains a generative trade-event model with scale-invariant features designed to transfer across equity markets.

**Why it matters:** Supports cross-market equity order-flow simulation and synthetic microstructure data without asset-specific tokenization.

**Notes:** 2nd ICML Workshop on Foundation Models for Structured Data (FMSD 2026); non-archival workshop paper. Authors follow the accepted FMSD record; the later arXiv version has a revised author list.

**Links:** [Official venue record](<https://openreview.net/forum?id=anK6dppdfa>) · [Paper](<https://openreview.net/forum?id=anK6dppdfa>)

---
