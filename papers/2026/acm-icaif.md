<!-- Generated from data/papers.yaml and data/coverage.yaml by scripts/render.py. Do not edit directly. -->

# ACM ICAIF 2026

**Coverage status:** Pending

**Checked on:** 2026-12-23

**Cataloged eligible papers:** 12

**Tracks checked:** Main

**Tracks pending:** Main (partially screened: Twelve main papers verified in targeted batches. The remaining 203 of 215 entries still need screening.) · Workshop (source mapped: Official workshop-paper entry point is linked from the main roster; individual workshop records remain unscreened.)

**Official audit sources:** [Source 1](<https://icaif2026.org/accepted-papers/>) · [Source 2](<https://icaif2026.org/accepted-papers/#paper-772>) · [Source 3](<https://icaif2026.org/accepted-papers/#paper-633>) · [Source 4](<https://icaif2026.org/accepted-papers/#paper-797>) · [Source 5](<https://icaif2026.org/accepted-papers/#paper-1095>) · [Source 6](<https://icaif2026.org/accepted-papers/#paper-1068>) · [Source 7](<https://icaif2026.org/accepted-papers/#paper-329>) · [Source 8](<https://icaif2026.org/accepted-papers/#paper-985>) · [Source 9](<https://icaif2026.org/accepted-papers/#paper-1092>) · [Source 10](<https://icaif2026.org/accepted-papers/#paper-696>) · [Source 11](<https://icaif2026.org/accepted-papers/#paper-1067>) · [Source 12](<https://icaif2026.org/accepted-papers/#paper-841>) · [Source 13](<https://icaif2026.org/accepted-papers/#paper-1060>) · [Source 14](<https://doi.org/10.1145/3858063.3858825>) · [Source 15](<https://doi.org/10.1145/3858063.3858783>) · [Source 16](<https://doi.org/10.1145/3858063.3858833>) · [Source 17](<https://doi.org/10.1145/3858063.3858909>) · [Source 18](<https://doi.org/10.1145/3858063.3858904>) · [Source 19](<https://doi.org/10.1145/3858063.3858709>) · [Source 20](<https://doi.org/10.1145/3858063.3858806>) · [Source 21](<https://doi.org/10.1145/3858063.3858903>) · [Source 22](<https://doi.org/10.1145/3858063.3858844>) · [Source 23](<https://doi.org/10.1145/3858063.3858900>)

**Coverage notes:** The current 12 selections match ACM proceedings metadata by title and author set. Ten previously accepted records now have publication details. The remaining main papers and workshops still need content screening.

12 verified papers curated for direct relevance to quantitative finance and asset management. Tracks are separated so main-conference, workshop, position, and affinity status remains visible.

[← Back to the main index](../../README.md)

## Main Conference (12)

### [Adversarial Post-Training of Foundation Models for High-Frequency Trading](<https://arxiv.org/abs/2610.25604>)

**Catalog ID:** 2026-acm-icaif-bismuth-adversarial-post-training

**Authors:** Alexandre Bismuth, Kang Li, Aramis Marti-Shahandeh, Valentin Mohl, Jakob Foerster, Anisoara Calinescu

**Venue / year:** ACM ICAIF · 2026

**Track / presentation:** Main · Oral

**Status / verified:** Published · 2026-12-18

**Topics:** Market Simulation · Market Microstructure · Evaluation

**Assets / frequency:** Not specified

**Identifiers:** arXiv 2610.25604 · DOI 10.1145/3858063.3858908

**Focus:** Uses a critic to score sequences of simulated orders processed by a matching engine. Low-rank updates to the generator target errors that accumulate when it feeds its own orders back into the simulation.

**Why it matters:** Before comparing trading strategies in a simulator, check whether its order flow drifts over time. The authors report less drift on held-out sequences. This test does not establish realistic market impact or trading profits.

**Notes:** Oral #1092. The six authors and DOI match the ACM registration and the author PDF (arXiv v1). The study also documents ways a generator can exploit the scoring rule.

**Links:** [Official venue record](<https://icaif2026.org/accepted-papers/#paper-1092>) · [Paper](<https://arxiv.org/abs/2610.25604>) · [Code](<https://github.com/alexandre-bismuth/WGAN-Post-Training>)

---

### [Agentic Quantitative Trading: A Survey of Workflows, Systems, and Evaluation](<https://arxiv.org/abs/2608.31041>)

**Catalog ID:** 2026-acm-icaif-hua-agentic-trading-survey

**Authors:** Fengrui Hua, Hengyi Yang, Xinlei Hao, Haohan Zhang, Bokai Cao, Yiyan Qi, Jia Li, Jian Guo

**Venue / year:** ACM ICAIF · 2026

**Track / presentation:** Main · Oral

**Status / verified:** Published · 2026-12-23

**Topics:** Financial Agents · Evaluation

**Assets / frequency:** Not specified

**Identifiers:** arXiv 2608.31041 · DOI 10.1145/3858063.3858844

**Focus:** Surveys how trading agents turn signals into positions and orders. It compares benchmarks by the decisions agents make, the information available at decision time and the treatment of execution costs and risk.

**Why it matters:** A portfolio team can use this comparison to check whether a trading evaluation accounts for liquidity, slippage and market exposure before relying on a backtest to allocate capital.

**Notes:** ICAIF 2026 main oral #841. ACM proceedings metadata via Crossref, pp. 93-101, published online 13 November 2026. Table 2 and Section 4 of the manuscript summarize prior evaluations. The survey reports no new live trial.

**Links:** [Official venue record](<https://icaif2026.org/accepted-papers/#paper-841>) · [Paper](<https://arxiv.org/abs/2608.31041>)

---

### [FlowLOB: Efficient and Controllable Limit Order Book Generation with Flow Matching](<https://arxiv.org/abs/2608.13096>)

**Catalog ID:** 2026-acm-icaif-wang-flowlob

**Authors:** Zhuohan Wang, Andreea Bacalum, Ollie Olby, Carmine Ventre, Namid Stillman

**Venue / year:** ACM ICAIF · 2026

**Track / presentation:** Main · Oral

**Status / verified:** Published · 2026-12-23

**Topics:** Market Simulation · Synthetic Data · Market Microstructure

**Assets / frequency:** Not specified

**Identifiers:** arXiv 2608.13096 · DOI 10.1145/3858063.3858825

**Focus:** Uses conditional flow matching to synthesize limit-order-book paths, with scenario controls and transfer to held-out instruments.

**Why it matters:** Provides controllable synthetic market trajectories for testing market-microstructure models; the reported comparison concerns HKEX data rather than live trading profitability.

**Notes:** ICAIF 2026 main oral #772. ACM proceedings metadata via Crossref, pp. 1276-1284, published online 13 November 2026. The author abstract covers controllable generation. No code link verified.

**Links:** [Official venue record](<https://icaif2026.org/accepted-papers/#paper-772>) · [Paper](<https://arxiv.org/abs/2608.13096>)

---

### [Internalizing Investment Mandates: A Neurosymbolic RL Approach to Portfolio Allocation](<https://arxiv.org/abs/2611.17329>)

**Catalog ID:** 2026-acm-icaif-yildiz-investment-mandates

**Authors:** Zeynep Yıldız, Satchit Chatterji, Ercan Atam, Erman Acar

**Venue / year:** ACM ICAIF · 2026

**Track / presentation:** Main · Poster

**Status / verified:** Published · 2026-12-23

**Topics:** Asset Allocation · Portfolio Optimization · Risk Management · Market Regimes

**Assets / frequency:** Not specified

**Identifiers:** arXiv 2611.17329 · DOI 10.1145/3858063.3858904

**Focus:** Trains a continuous portfolio policy with a differentiable Monte Carlo estimate of mandate compliance, using market-regime-dependent allocation rules rather than a separate deployment-time rule-correction layer.

**Why it matters:** Directly evaluates whether portfolio weights satisfy investment mandates. The reported compliance improvement is not a hard guarantee or evidence of a production-ready profitable strategy: the tested setting uses one ETF universe and omits transaction costs and slippage.

**Notes:** ICAIF 2026 main poster #1068. ACM proceedings metadata via Crossref, pp. 1495-1503, published online 13 November 2026. The author manuscript evaluates compliance for deterministic mean actions. Stochastic actions can violate more rules. No code link verified.

**Links:** [Official venue record](<https://icaif2026.org/accepted-papers/#paper-1068>) · [Paper](<https://arxiv.org/abs/2611.17329>)

---

### [LOB-Impact Benchmark: Emergent Market Impact in Generative Limit Order Book Models](<https://arxiv.org/abs/2610.27100>)

**Catalog ID:** 2026-acm-icaif-nigmatulin-lob-impact

**Authors:** George Nigmatulin, Valentin Mohl, Sascha Frey, Kang Li, Aramis Marti-Shahandeh, Mihai Cucuringu, Anisoara Calinescu, Jakob Foerster, Stefan Zohren

**Venue / year:** ACM ICAIF · 2026

**Track / presentation:** Main · Oral

**Status / verified:** Published · 2026-12-23

**Topics:** Market Simulation · Market Microstructure · Execution · Evaluation

**Assets / frequency:** Equities

**Identifiers:** arXiv 2610.27100 · DOI 10.1145/3858063.3858909

**Focus:** Tests generative order-book models by injecting execution metaorders and comparing their impact and relaxation with a blind simulator control.

**Why it matters:** Checks whether trading-agent world models respond credibly to the agent’s own orders, rather than matching only historical distributions; tested models did not reproduce impact decay.

**Notes:** ICAIF 2026 main oral #1095. ACM proceedings metadata via Crossref, pp. 1375-1383, published online 13 November 2026. The author manuscript links the lob\_impact repository. Findings apply to the tested models and stocks. Code was not run.

**Links:** [Official venue record](<https://icaif2026.org/accepted-papers/#paper-1095>) · [Paper](<https://arxiv.org/abs/2610.27100>) · [Code](<https://github.com/george-nigmatulin/lob_impact>)

---

### [Market Impact Estimation via Causal Foundation Models](<https://arxiv.org/abs/2610.12537>)

**Catalog ID:** 2026-acm-icaif-thumm-causal-market-impact

**Authors:** Dennis Thumm, Ying Chen

**Venue / year:** ACM ICAIF · 2026

**Track / presentation:** Main · Poster

**Status / verified:** Published · 2026-12-18

**Topics:** Execution · Market Microstructure · Market Simulation

**Assets / frequency:** Equities, Crypto

**Identifiers:** arXiv 2610.12537 · DOI 10.1145/3858063.3858882

**Focus:** Trains a model on simulated markets with hidden information flows to compare price paths with and without a large order. Tests its response in a limit order book simulator and on equity and crypto flow bursts.

**Why it matters:** An execution desk needs to separate the price move caused by a trade from news that prompted the trade. The simulated counterfactual provides a check on impact estimates. Real flow bursts alone cannot establish that effect.

**Notes:** Roster #985 lists only Dennis Thumm. The ACM DOI record and the author PDF (arXiv v2) both credit Dennis Thumm and Ying Chen. The training market omits order queues and cancellations.

**Links:** [Official venue record](<https://icaif2026.org/accepted-papers/#paper-985>) · [Paper](<https://arxiv.org/abs/2610.12537>) · [Code](<https://github.com/thummd/causal-market-simulator>)

---

### [Neural Estimation of Irreversibility in Real and Simulated Limit Order Book Paths](<https://arxiv.org/abs/2610.16151>)

**Catalog ID:** 2026-acm-icaif-order-book-irreversibility

**Authors:** Hyeonjun Yeo, Doohwi Cha, Yoontae Hwang

**Venue / year:** ACM ICAIF · 2026

**Track / presentation:** Main · Oral

**Status / verified:** Published · 2026-12-23

**Topics:** Market Simulation · Market Microstructure · Evaluation

**Assets / frequency:** Equities

**Identifiers:** arXiv 2610.16151 · DOI 10.1145/3858063.3858900

**Focus:** The authors compare networks that see the same order book events with and without their sequence. A calibrated simulator matches the aggregate asymmetry between forward and reversed paths but misses much of the contribution from event order.

**Why it matters:** Before testing execution rules that react to a sequence of orders, check whether the simulator reproduces the timing structure those rules use. Matching an aggregate path statistic can hide a poor model of event ordering.

**Notes:** ICAIF 2026 main oral #1060. ACM proceedings metadata via Crossref, pp. 1348-1356, published online 13 November 2026. The author abstract compares Nasdaq paths with a queue-reactive simulator. The result depends on aggregation scale and does not establish execution gains.

**Links:** [Official venue record](<https://icaif2026.org/accepted-papers/#paper-1060>) · [Paper](<https://arxiv.org/abs/2610.16151>)

---

### [One Basket, Many Experts: Decorrelated Re-ranking for Financial Asset Recommendation](<https://arxiv.org/abs/2611.05952>)

**Catalog ID:** 2026-acm-icaif-unno-one-basket-many-experts

**Authors:** Ryuki Unno, Keigo Sakurai, Koshi Watanabe, Keisuke Maeda, Takahiro Ogawa, Miki Haseyama

**Venue / year:** ACM ICAIF · 2026

**Track / presentation:** Main · Poster

**Status / verified:** Published · 2026-12-23

**Topics:** Asset Allocation · Portfolio Optimization · Evaluation

**Assets / frequency:** Not specified

**Identifiers:** arXiv 2611.05952 · DOI 10.1145/3858063.3858783

**Focus:** Re-ranks an expert-following asset list by retaining leading recommendations and replacing selected positions with less-correlated alternatives.

**Why it matters:** Makes the recommendation-relevance versus portfolio-performance trade-off explicit; the authors attribute gains in their dataset to return differences rather than a general reduction in basket volatility.

**Notes:** ICAIF 2026 main poster #633. ACM proceedings metadata via Crossref, pp. 1427-1435, published online 13 November 2026. Results in the author abstract depend on the evaluation protocol and market phase. No code link verified.

**Links:** [Official venue record](<https://icaif2026.org/accepted-papers/#paper-633>) · [Paper](<https://arxiv.org/abs/2611.05952>)

---

### [Probabilistic Limit Order Book Forecasting with Conditional Diffusion Models](<https://arxiv.org/abs/2610.25495>)

**Catalog ID:** 2026-acm-icaif-chen-lobgrad

**Authors:** Junyu Chen, Franklin Liu, Moshu Xu, Lijian Yang

**Venue / year:** ACM ICAIF · 2026

**Track / presentation:** Main · Oral

**Status / verified:** Published · 2026-12-23

**Topics:** Market Microstructure · Market Simulation · Execution

**Assets / frequency:** Crypto, Equities

**Identifiers:** arXiv 2610.25495 · DOI 10.1145/3858063.3858903

**Focus:** LOBGrad encodes recent order book snapshots in a recurrent state and generates alternative paths for future queues. The authors evaluate depth forecasts on BTC/USDT, GOOGL and META.

**Why it matters:** A seller can compare an immediate trade with several limit prices by estimating the average cost of each action across simulated paths. The BTC example uses a simplified fill rule that may miss real queue priority.

**Notes:** ICAIF 2026 main oral #1067. ACM proceedings metadata via Crossref, pp. 1357-1365, published online 13 November 2026. Section 5.3 of arXiv v1 provides an execution example. Live fills were not verified.

**Links:** [Official venue record](<https://icaif2026.org/accepted-papers/#paper-1067>) · [Paper](<https://arxiv.org/abs/2610.25495>)

---

### [Reinforcement Learning with Hawkes-Structured Networks for Market Making](<https://arxiv.org/abs/2610.16524>)

**Catalog ID:** 2026-acm-icaif-acero-hawkes-market-making

**Authors:** Fernando Acero, Philipp Plank, Yufei Zhang

**Venue / year:** ACM ICAIF · 2026

**Track / presentation:** Main · Oral

**Status / verified:** Published · 2026-12-23

**Topics:** Market Microstructure · Execution

**Assets / frequency:** Not specified

**Identifiers:** arXiv 2610.16524 · DOI 10.1145/3858063.3858806

**Focus:** Learns how much weight to give recent orders at different time scales while training a market maker to set quotes. The authors compare the resulting policies under several patterns of clustered order arrivals.

**Why it matters:** A burst of orders can change the risk of quoting at the current spread. The policy uses the timing of earlier trades to adjust quotes in single- and multi-asset settings.

**Notes:** ICAIF 2026 main oral #696. ACM proceedings metadata via Crossref, pp. 1250-1258, published online 13 November 2026. The author abstract and introduction describe modeled order flows. Live execution was not verified.

**Links:** [Official venue record](<https://icaif2026.org/accepted-papers/#paper-696>) · [Paper](<https://arxiv.org/abs/2610.16524>)

---

### [SAiFE-gym: Model-based Environments for Automated Market Making with Concentrated Liquidity](<https://arxiv.org/abs/2609.17788>)

**Catalog ID:** 2026-acm-icaif-chionas-saife-gym

**Authors:** Georgios Chionas, Charalampos Kleitsikas, Stefanos Leonardos, Leandro Sánchez-Betancourt, Carmine Ventre

**Venue / year:** ACM ICAIF · 2026

**Track / presentation:** Main · Poster

**Status / verified:** Published · 2026-12-23

**Topics:** Market Simulation · Market Microstructure · Asset Allocation · Evaluation

**Assets / frequency:** Crypto

**Identifiers:** arXiv 2609.17788 · DOI 10.1145/3858063.3858833

**Focus:** Provides modular, vectorized environments for learning liquidity-allocation policies in constant-product markets with concentrated liquidity.

**Why it matters:** Makes liquidity ranges, market frictions and uncertain market parameters explicit when evaluating reinforcement-learning market makers; simulation results do not establish live trading profitability.

**Notes:** ICAIF 2026 main poster #797. ACM proceedings metadata via Crossref, pp. 604-612, published online 13 November 2026. The author abstract and introduction describe the environment. The paper links SAiFE\_gym. Code was not run.

**Links:** [Official venue record](<https://icaif2026.org/accepted-papers/#paper-797>) · [Paper](<https://arxiv.org/abs/2609.17788>) · [Code](<https://github.com/giorgoschionas/SAiFE_gym>)

---

### [Signature Methods for Optimal Market Making](<https://arxiv.org/abs/2606.19772>)

**Catalog ID:** 2026-acm-icaif-primavera-signature-market-making

**Authors:** Alberto Gennaro, Thibaut Mastrolia, Francesca Primavera

**Venue / year:** ACM ICAIF · 2026

**Track / presentation:** Main · Oral

**Status / verified:** Published · 2026-12-23

**Topics:** Market Microstructure · Execution · Risk Management

**Assets / frequency:** Not specified

**Identifiers:** arXiv 2606.19772 · DOI 10.1145/3858063.3858709

**Focus:** Uses path signatures to express a mean-variance market-making objective and learns bid and ask quotes with the Sig-REINFORCE algorithm.

**Why it matters:** Directly studies quote selection and inventory-risk trade-offs for a market maker; the reported evaluation uses simulated Poisson and self-exciting Hawkes order arrivals against PPO, not live trading profitability.

**Notes:** ICAIF 2026 main oral #329. ACM proceedings metadata via Crossref, pp. 1214-1222, published online 13 November 2026. The proceedings and arXiv v2 list Gennaro first. The conference roster lists Primavera first. This entry follows the proceedings. Only the abstract was reviewed for content.

**Links:** [Official venue record](<https://icaif2026.org/accepted-papers/#paper-329>) · [Paper](<https://arxiv.org/abs/2606.19772>)

---
