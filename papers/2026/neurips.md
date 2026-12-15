<!-- Generated from data/papers.yaml and data/coverage.yaml by scripts/render.py. Do not edit directly. -->

# NeurIPS 2026

**Coverage status:** Pending

**Checked on:** 2026-12-15

**Cataloged eligible papers:** 4

**Tracks checked:** Main

**Tracks pending:** Main (partially screened: Four main-conference acceptances verified in targeted follow-ups; the complete accepted roster has not been screened.) · Workshop (source mapped: Workshop or organizer paper roster was source-mapped but not fully screened at paper level.) · Affinity (source mapped: Affinity-event or poster roster was source-mapped but not fully screened at paper level.)

**Official audit sources:** [Source 1](<https://neurips.cc/virtual/2026/papers.html>) · [Source 2](<https://proceedings.neurips.cc/paper/2026>) · [Source 3](<https://neurips.cc/Conferences/2026/DatasetsBenchmarks/AcceptedPapers>) · [Source 4](<https://neurips.cc/virtual/2026/events/workshop>) · [Source 5](<https://neurips.cc/virtual/2026/affinity_events>) · [Source 6](<https://neurips.cc/static/virtual/data/neurips-2026-orals-posters.json>) · [Source 7](<https://neurips.cc/virtual/2026/poster/153971>) · [Source 8](<https://neurips.cc/virtual/2026/poster/150234>) · [Source 9](<https://neurips.cc/virtual/2026/poster/150779>) · [Source 10](<https://neurips.cc/virtual/2026/poster/149780>)

**Coverage notes:** Official main-conference records for AlphaPareto, AlphaPROBE, Learning-Augmented Online Portfolio Selection and Hermes are included. Four papers are a lower bound, not a complete venue-year audit. Main remains partial; workshop and affinity gaps remain. Scaling Point-in-Time Language Models and LiveOption have official Evaluations and Datasets identities outside the current controlled track set; neither is relabeled as main.

4 verified papers curated for direct relevance to quantitative finance and asset management. Tracks are separated so main-conference, workshop, position, and affinity status remains visible.

[← Back to the main index](../../README.md)

## Main Conference (4)

### [AlphaPareto: Formulaic Alpha Discovery with LLM-Guided Multi-Objective Reinforcement Learning](<https://openreview.net/forum?id=H8C7jHFbSI>)

**Catalog ID:** 2026-neurips-zhao-alphapareto

**Authors:** Yingbo Zhao, Zeyu Yang, Zhoufan Zhu

**Venue / year:** NeurIPS · 2026

**Track / presentation:** Main · Poster

**Status / verified:** Accepted · 2026-12-04

**Topics:** Alpha Modeling

**Assets / frequency:** Not specified

**Identifiers:** arXiv 2609.34188 · OpenReview H8C7jHFbSI

**Focus:** Builds formulaic trading signals with reinforcement learning whose state includes an LLM encoding of the evolving alpha pool. A vector reward and Pareto regularization balance prediction, temporal stability, perturbation robustness, and signal diversity.

**Why it matters:** Targets the construction of complementary alpha signals for quantitative trading. The design makes trade-offs among signal qualities explicit; abstract-level evidence does not establish live-market profitability, transaction-cost robustness, or out-of-sample guarantees.

**Notes:** Official NeurIPS 2026 paper-directory data at https://neurips.cc/static/virtual/data/neurips-2026-orals-posters.json explicitly records Accept (poster), sourceurl NeurIPS.cc/2026/Conference, and OpenReview H8C7jHFbSI for this exact title and three authors, establishing main-conference acceptance. Read the official poster abstract only; OpenReview API returned HTTP 403 and was not used as independent proof. Project link comes from the official record and was not executed. No final proceedings publication or numerical performance verified. One targeted addition does not complete the main roster or other tracks.

**Links:** [Official venue record](<https://neurips.cc/virtual/2026/poster/153971>) · [Paper](<https://openreview.net/forum?id=H8C7jHFbSI>) · [Code](<https://github.com/BiQiBaoWinner/AlphaPareto>)

---

### [AlphaPROBE: Alpha Mining via Principled Retrieval and On-graph Biased Evolution](<https://openreview.net/forum?id=jnNAuSXHv2>)

**Catalog ID:** 2026-neurips-guo-alphaprobe

**Authors:** Taian Guo, Haiyang Shen, Junyu Luo, Binqi Chen, Hongjun Ding, Jinsheng Huang, Luchen Liu, Yun Ma, Ming Zhang

**Venue / year:** NeurIPS · 2026

**Track / presentation:** Main · Poster

**Status / verified:** Accepted · 2026-12-07

**Topics:** Alpha Modeling

**Assets / frequency:** Not specified

**Identifiers:** arXiv 2602.11917 · OpenReview jnNAuSXHv2

**Focus:** Organizes alpha factors and their evolutionary relationships as a directed acyclic graph. A Bayesian retriever selects promising seeds, while a graph-aware generator uses their ancestry to reduce redundant factor searches.

**Why it matters:** Directly targets trading-signal discovery and the allocation of search effort across a factor pool. The authors report stock-market benchmark improvements; abstract-level evidence does not establish live profitability, transaction-cost robustness, or general out-of-sample guarantees.

**Notes:** Fresh official NeurIPS 2026 directory data explicitly records Accept (poster), sourceurl NeurIPS.cc/2026/Conference, OpenReview jnNAuSXHv2, this title and nine authors. The official poster page was read directly (HTTP 200), establishing main-conference acceptance and supplying the abstract and code URL. The older arXiv v1 describes only Chinese datasets whereas the conference abstract includes US datasets; use the conference abstract without mixing numerical results. Code was not run, full paper/proofs were not reviewed, and final proceedings publication was not established. This targeted addition does not complete roster screening.

**Links:** [Official venue record](<https://neurips.cc/virtual/2026/poster/150234>) · [Paper](<https://openreview.net/forum?id=jnNAuSXHv2>) · [Code](<https://github.com/gta0804/AlphaPROBE>)

---

### [Hermes: A Multi-Scale Spatial-Temporal Hypergraph Network for Stock Time Series Forecasting](<https://arxiv.org/abs/2509.23668>)

**Catalog ID:** 2026-neurips-qiu-hermes

**Authors:** Xiangfei Qiu, Liu Yang, Xiangyu Xu, Hanyin Cheng, Xingjian Wu, Rongjia Wu, Zhang Zhigang, Tu ding, Chenjuan Guo, Bin Yang, Christian S. Jensen, Jilin Hu

**Venue / year:** NeurIPS · 2026

**Track / presentation:** Main · Poster

**Status / verified:** Accepted · 2026-12-15

**Topics:** Alpha Modeling

**Assets / frequency:** Not specified

**Identifiers:** arXiv 2509.23668 · OpenReview nMUDgtUWOF

**Focus:** Models stock-return signals with industry hyperedges, lead-lag aggregation and cross-scale information exchange; evaluates forecasts and portfolio Sharpe ratios on three US equity datasets.

**Why it matters:** Directly supports ranking stocks for investment using predicted one-day returns. The reported benchmark gains depend on predefined relationships and historical market data; selected sections do not establish implementable returns after trading costs or performance in live markets.

**Notes:** Official NeurIPS roster confirms main Conference acceptance (poster). Author spellings follow that roster, including Zhang Zhigang and Tu ding; the poster and arXiv use Zhigang Zhang and Ding Tu. Read official abstract/poster and arXiv v3 sections 3.7, 4.1 and Appendices A-B. The pre-conference version notes industry-map and scalability limits; exact accepted-text identity, final proceedings and code execution were not verified.

**Links:** [Official venue record](<https://neurips.cc/virtual/2026/poster/149780>) · [Paper](<https://arxiv.org/abs/2509.23668>)

---

### [Learning-Augmented Online Portfolio Selection: Optimal Robustness-Consistency Tradeoffs](<https://openreview.net/forum?id=fRxSvIiNAR>)

**Catalog ID:** 2026-neurips-zhang-learning-augmented-portfolio

**Authors:** Ziliang Zhang, Tianming Zhao, Albert Zomaya

**Venue / year:** NeurIPS · 2026

**Track / presentation:** Main · Poster

**Status / verified:** Accepted · 2026-12-10

**Topics:** Portfolio Optimization

**Assets / frequency:** Not specified

**Identifiers:** OpenReview fRxSvIiNAR

**Focus:** Studies online portfolio allocation with potentially unreliable predictions. The authors characterize a robustness–consistency tradeoff relative to a geometric-mean benchmark and examine how prediction errors and transaction costs constrain achievable guarantees.

**Why it matters:** Directly addresses how an investor should use forecasts while retaining protection against bad advice. The official abstract describes theoretical results under specified market and cost models; it does not establish profitable live trading or robustness to every market friction.

**Notes:** Fresh official NeurIPS 2026 directory data records Accept (poster), sourceurl NeurIPS.cc/2026/Conference, this title, three authors and OpenReview fRxSvIiNAR. Read the official poster abstract directly (HTTP 200); no full-paper proof audit, code execution or final proceedings publication verified. One targeted addition leaves main-roster coverage partial.

**Links:** [Official venue record](<https://neurips.cc/virtual/2026/poster/150779>) · [Paper](<https://openreview.net/forum?id=fRxSvIiNAR>)

---
