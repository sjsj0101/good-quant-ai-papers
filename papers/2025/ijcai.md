<!-- Generated from data/papers.yaml and data/coverage.yaml by scripts/render.py. Do not edit directly. -->

# IJCAI 2025

**Coverage status:** Pending

**Checked on:** 2026-12-28

**Cataloged eligible papers:** 7

**Tracks checked:** Main

**Tracks pending:** Main (partially screened: Targeted screening of six main papers and one AI4Tech paper. Other accepted papers remain to be checked.) · Workshop (source mapped: Workshop or organizer paper roster was source-mapped but not fully screened at paper level.)

**Official audit sources:** [Source 1](<https://2025.ijcai.org/>) · [Source 2](<https://www.ijcai.org/proceedings/2025/>) · [Source 3](<https://ijcai.org/proceedings/2025/834>) · [Source 4](<https://ijcai.org/proceedings/2025/1054>) · [Source 5](<https://2025.ijcai.org/author-presentation-requirements/>) · [Source 6](<https://ijcai.org/proceedings/2025/364>) · [Source 7](<https://ijcai.org/proceedings/2025/618>) · [Source 8](<https://ijcai.org/proceedings/2025/673>) · [Source 9](<https://ijcai.org/proceedings/2025/837>) · [Source 10](<https://ijcai.org/proceedings/2025/842>)

**Coverage notes:** Seven papers checked in the proceedings, six in the Main Track and one in AI4Tech. This update covers stock forecasting, signal allocation and asset pricing. The remaining proceedings and workshops still require screening.

7 verified papers curated for direct relevance to quantitative finance and asset management. Tracks are separated so main-conference, workshop, position, and affinity status remains visible.

[← Back to the main index](../../README.md)

## Main Conference (7)

### [AlphaGAT: A Two-Stage Learning Approach for Adaptive Portfolio Selection](<https://ijcai.org/proceedings/2025/834>)

**Catalog ID:** 2025-ijcai-li-alphagat

**Authors:** Shicheng Li, Jinshan Zhang, Feng Wang

**Venue / year:** IJCAI · 2025

**Track / presentation:** Main · Oral

**Subvenue:** Main Track

**Status / verified:** Published · 2026-12-27

**Topics:** Portfolio Optimization · Alpha Modeling · Asset Allocation

**Assets / frequency:** Not specified

**Identifiers:** DOI 10.24963/ijcai.2025/834

**Focus:** AlphaGAT first extracts signals at several time scales and across assets. A reinforcement learning policy then uses graph attention to adjust the influence of each signal when allocating the portfolio.

**Why it matters:** The method links factor selection to changes in portfolio weights. The authors report improvements in their historical tests. Turnover and trading costs are important when assessing whether to change weights this frequently.

**Notes:** IJCAI 2025, Main Track, pp. 7500–7508. The venue requires both oral and poster presentations for this track. Verified the proceedings abstract and DOI record. No independent backtest.

**Links:** [Official venue record](<https://ijcai.org/proceedings/2025/834>) · [Paper](<https://ijcai.org/proceedings/2025/834>)

---

### [Asset Pricing with Contrastive Adversarial Variational Bayes](<https://ijcai.org/proceedings/2025/842>)

**Catalog ID:** 2025-ijcai-liu-cavb

**Authors:** 【20†Ruirui Liu】, 【21†Huichou Huang】, 【22†Johannes Ruf】

**Venue / year:** IJCAI · 2025

**Track / presentation:** Main · Oral

**Subvenue:** Main Track

**Status / verified:** Published · 2026-12-28

**Topics:** Factor Investing · Alpha Modeling · Portfolio Optimization

**Assets / frequency:** Not specified

**Identifiers:** DOI 10.24963/ijcai.2025/842

**Focus:** The model uses adversarial estimation for latent factors and a contrastive objective for factor exposures conditioned on firm characteristics. The authors report higher Sharpe ratios after modeled costs for long-only and long-short portfolios.

**Why it matters:** The portfolio tests connect cross-sectional pricing errors to decisions about which stocks to hold. Their interpretation depends on the return sample and the transaction cost assumptions.

**Notes:** IJCAI 2025, Main Track, pp. 7572–7579. The conference specifies oral and poster presentations. Checked the proceedings abstract and selected text. No independent backtest.

**Links:** [Official venue record](<https://ijcai.org/proceedings/2025/842>) · [Paper](<https://ijcai.org/proceedings/2025/842>)

---

### [COGRASP: Co-Occurrence Graph Based Stock Price Forecasting](<https://ijcai.org/proceedings/2025/837>)

**Catalog ID:** 2025-ijcai-li-cograsp

**Authors:** 【20†Zhengze Li】, 【21†Zilin Song】, 【22†Tingting Yuan】, 【23†Xiaoming Fu】

**Venue / year:** IJCAI · 2025

**Track / presentation:** Main · Oral

**Subvenue:** Main Track

**Status / verified:** Published · 2026-12-28

**Topics:** Financial Forecasting · Alpha Modeling · Alternative Data

**Assets / frequency:** Not specified

**Identifiers:** DOI 10.24963/ijcai.2025/837

**Focus:** COGRASP links stocks mentioned together in text and combines forecasts across several time horizons. The authors report stronger correlations between signals and returns on their historical benchmarks.

**Why it matters:** The graph offers a way to update the relationships used in stock ranking as new reports arrive. A trading test would need to respect the time each mention became available.

**Notes:** IJCAI 2025, Main Track, pp. 7527–7535. The conference specifies oral and poster presentations. Checked the proceedings abstract and selected text. No independent backtest.

**Links:** [Official venue record](<https://ijcai.org/proceedings/2025/837>) · [Paper](<https://ijcai.org/proceedings/2025/837>)

---

### [Dynamic Higher-Order Relations and Event-Driven Temporal Modeling for Stock Price Forecasting](<https://ijcai.org/proceedings/2025/673>)

**Catalog ID:** 2025-ijcai-park-dynamic-higher-order

**Authors:** 【20†Kijeong Park】, 【21†Sungchul Hong】, 【22†Jong-June Jeon】

**Venue / year:** IJCAI · 2025

**Track / presentation:** Main · Oral

**Subvenue:** Main Track

**Status / verified:** Published · 2026-12-28

**Topics:** Financial Forecasting · Risk Management

**Assets / frequency:** Not specified

**Identifiers:** DOI 10.24963/ijcai.2025/673

**Focus:** The model tracks changing groups of stocks with a dynamic hypergraph and uses a Hawkes process to represent bursts of simultaneous price moves. The authors evaluate both forecast quality and portfolio stability.

**Why it matters:** When several holdings move together abruptly, a portfolio formed from individual stock forecasts can be concentrated in a single risk. The benchmarks give a way to test whether modeling these events affects portfolio stability.

**Notes:** IJCAI 2025, Main Track, pp. 6048–6056. The conference specifies oral and poster presentations. Checked the proceedings abstract and selected text. No independent backtest.

**Links:** [Official venue record](<https://ijcai.org/proceedings/2025/673>) · [Paper](<https://ijcai.org/proceedings/2025/673>)

---

### [Enhancing Portfolio Optimization via Heuristic-Guided Inverse Reinforcement Learning with Multi-Objective Reward and Graph-based Policy Learning](<https://ijcai.org/proceedings/2025/1054>)

**Catalog ID:** 2025-ijcai-zhang-heuristic-guided-portfolio

**Authors:** Wenyi Zhang, Renjun Jia, Yanhao Wang, Dawei Cheng, Minghao Zhao, Cen Chen

**Venue / year:** IJCAI · 2025

**Track / presentation:** Main · Oral

**Subvenue:** Special Track on AI4Tech: AI Enabling Critical Technologies

**Status / verified:** Published · 2026-12-27

**Topics:** Portfolio Optimization · Risk Management · Asset Allocation

**Assets / frequency:** Not specified

**Identifiers:** DOI 10.24963/ijcai.2025/1054

**Focus:** The authors generate example portfolios with sector diversification and correlation constraints. An inverse reinforcement learning model learns a reward from these examples and uses a graph of stock relationships to select portfolio weights.

**Why it matters:** The approach makes the initial diversification assumptions explicit. The authors report higher risk-adjusted returns than the tested baselines. The results depend on the example strategies and may change under different trading constraints.

**Notes:** IJCAI 2025, Special Track on AI4Tech: AI Enabling Critical Technologies, pp. 9483–9491. The venue requires both oral and poster presentations for this track. Verified the proceedings abstract and DOI record. No independent backtest.

**Links:** [Official venue record](<https://ijcai.org/proceedings/2025/1054>) · [Paper](<https://ijcai.org/proceedings/2025/1054>)

---

### [Linear Trading Position with Sparse Spectrum](<https://ijcai.org/proceedings/2025/618>)

**Catalog ID:** 2025-ijcai-lai-sparse-spectrum

**Authors:** 【20†Zhao-Rong Lai】, 【21†Haisheng Yang】

**Venue / year:** IJCAI · 2025

**Track / presentation:** Main · Oral

**Subvenue:** Main Track

**Status / verified:** Published · 2026-12-28

**Topics:** Portfolio Optimization · Alpha Modeling

**Assets / frequency:** Not specified

**Identifiers:** DOI 10.24963/ijcai.2025/618

**Focus:** The method learns how strongly to weight individual components of a signal matrix when translating forecasts into trading positions. The authors report robust results for a sparse weighting rule in their experiments.

**Why it matters:** A portfolio manager can compare this approach with keeping a fixed number of principal portfolios. The choice affects how much exposure goes to each predictive direction.

**Notes:** IJCAI 2025, Main Track, pp. 5554–5562. The conference specifies oral and poster presentations. Checked the proceedings abstract and selected text. No independent backtest.

**Links:** [Official venue record](<https://ijcai.org/proceedings/2025/618>) · [Paper](<https://ijcai.org/proceedings/2025/618>)

---

### [Multi-Scale Temporal Neural Network for Stock Trend Prediction Enhanced by Temporal Hyepredge Learning](<https://ijcai.org/proceedings/2025/364>)

**Catalog ID:** 2025-ijcai-song-mstnn

**Authors:** 【20†Lingyun Song】, 【21†Haodong Li】, 【22†Siyu Chen】, 【23†Xinbiao Gan】, 【24†Binze Shi】, 【25†Jie Ma】, 【26†Yudai Pan】, 【27†Xiaoqi Wang】, 【28†Xuequn Shang】

**Venue / year:** IJCAI · 2025

**Track / presentation:** Main · Oral

**Subvenue:** Main Track

**Status / verified:** Published · 2026-12-28

**Topics:** Financial Forecasting · Alpha Modeling

**Assets / frequency:** Not specified

**Identifiers:** DOI 10.24963/ijcai.2025/364

**Focus:** MSTNN combines convolutions over periodic price patterns with a temporal hypergraph connecting stocks in the same industries. The authors report better direction classification on two US stock datasets.

**Why it matters:** Direction forecasts can inform which stocks to buy or sell. The classification tests leave open how signal turnover and trading costs affect returns.

**Notes:** IJCAI 2025, Main Track, pp. 3272–3280. The conference specifies oral and poster presentations. Checked the proceedings abstract and selected text. No independent backtest.

**Links:** [Official venue record](<https://ijcai.org/proceedings/2025/364>) · [Paper](<https://ijcai.org/proceedings/2025/364>) · [Code](<https://github.com/sunlitsong/MSTNN>)

---
