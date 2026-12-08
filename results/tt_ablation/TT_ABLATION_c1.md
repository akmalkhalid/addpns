# Transposition-table ablation (preset: c1)

_Combined report (v1.1.1). The planning B=2 section is the original run; the other four sections were re-generated on 2026-12-08 with this preset and reproduce the CSV files in this folder exactly, apart from timing._

### hex3 — 9 instances, budget 300000, cap 45.0s (wall 0.6s)

| config | solve% | mean nodes | vs PNS | 95% CI | p | vs PNS+TT | 95% CI | p | mean stored |
|---|---|---|---|---|---|---|---|---|---|
| PNS | 100.0% | 556.3 | 1.0 | [1.0, 1.0] | 1.0 | 1.913 | [1.7, 2.202] | 0.0092 | 1002.1 |
| +data | 100.0% | 556.3 | 1.0 | [1.0, 1.0] | 1.0 | 1.913 | [1.7, 2.202] | 0.0092 | 1002.1 |
| PNS+TT | 100.0% | 280.2 | 0.523 | [0.454, 0.588] | 0.0092 | 1.0 | [1.0, 1.0] | 1.0 | 850.6 |
| PNS+TT+data | 100.0% | 280.2 | 0.523 | [0.454, 0.588] | 0.0092 | 1.0 | [1.0, 1.0] | 1.0 | 850.6 |
| ADDPNS+TT+data | 100.0% | 239.9 | 0.455 | [0.358, 0.578] | 0.0092 | 0.871 | [0.736, 1.041] | 0.1925 | 768.2 |
| df-pn | 100.0% | 476.9 | 0.829 | [0.688, 0.975] | 0.0756 | 1.586 | [1.295, 1.889] | 0.0129 | 365.6 |

**C1 headline** — data-driven initialization on the transposition-table substrate: nodes(PNS+TT+data)/nodes(PNS+TT) = **1.000** [1.000, 1.000], Wilcoxon p = 1.0000, n = 9 paired instances.

**Soundness by cross-configuration agreement**: 0 disagreement(s) among resolving configurations; 0 layered-DAG violation(s).

_(csv: tt_ablation_hex3.csv)_

### connect4_5x4 — 40 instances, budget 200000, cap 45.0s (wall 21.0s)

| config | solve% | mean nodes | vs PNS | 95% CI | p | vs PNS+TT | 95% CI | p | mean stored |
|---|---|---|---|---|---|---|---|---|---|
| PNS | 100.0% | 8822.1 | 1.0 | [1.0, 1.0] | 1.0 | 2.66 | [2.277, 3.098] | 0.0 | 8266 |
| +data | 100.0% | 7966.4 | 0.916 | [0.872, 0.962] | 0.0019 | 2.436 | [2.081, 2.824] | 0.0 | 7753.4 |
| PNS+TT | 100.0% | 2407.3 | 0.376 | [0.323, 0.44] | 0.0 | 1.0 | [1.0, 1.0] | 1.0 | 5777.2 |
| PNS+TT+data | 100.0% | 2380.9 | 0.363 | [0.311, 0.429] | 0.0 | 0.966 | [0.909, 1.025] | 0.3035 | 5694.7 |
| ADDPNS+TT+data | 95.0% | 2526.4 | 0.375 | [0.321, 0.443] | 0.0 | 0.999 | [0.922, 1.068] | 0.4095 | 6024.0 |
| df-pn | 100.0% | 4744.5 | 0.677 | [0.594, 0.775] | 0.0 | 1.8 | [1.685, 1.915] | 0.0 | 2582.9 |

**C1 headline** — data-driven initialization on the transposition-table substrate: nodes(PNS+TT+data)/nodes(PNS+TT) = **0.966** [0.909, 1.025], Wilcoxon p = 0.3035, n = 40 paired instances.

**Soundness by cross-configuration agreement**: 0 disagreement(s) among resolving configurations; 0 layered-DAG violation(s).

_(csv: tt_ablation_connect4_5x4.csv)_

### othello6_e10 — 30 instances, budget 200000, cap 45.0s (wall 1.0s)

| config | solve% | mean nodes | vs PNS | 95% CI | p | vs PNS+TT | 95% CI | p | mean stored |
|---|---|---|---|---|---|---|---|---|---|
| PNS | 100.0% | 36.8 | 1.0 | [1.0, 1.0] | 1.0 | 1.054 | [1.018, 1.104] | 0.0025 | 69.8 |
| +data | 100.0% | 34.2 | 1.003 | [0.959, 1.044] | 0.8241 | 1.057 | [1.014, 1.107] | 0.0249 | 65.8 |
| PNS+TT | 100.0% | 33.5 | 0.949 | [0.906, 0.982] | 0.0025 | 1.0 | [1.0, 1.0] | 1.0 | 67.1 |
| PNS+TT+data | 100.0% | 33.0 | 0.97 | [0.914, 1.022] | 0.1075 | 1.022 | [0.993, 1.054] | 0.3281 | 66.0 |
| ADDPNS+TT+data | 100.0% | 33.3 | 0.973 | [0.914, 1.029] | 0.2122 | 1.025 | [0.99, 1.063] | 0.3635 | 65.7 |
| df-pn | 100.0% | 41.7 | 1.122 | [1.042, 1.211] | 0.0251 | 1.183 | [1.098, 1.272] | 0.0005 | 32.6 |

**C1 headline** — data-driven initialization on the transposition-table substrate: nodes(PNS+TT+data)/nodes(PNS+TT) = **1.022** [0.993, 1.054], Wilcoxon p = 0.3281, n = 30 paired instances.

**Soundness by cross-configuration agreement**: 0 disagreement(s) among resolving configurations; 0 layered-DAG violation(s).

_(csv: tt_ablation_othello6_e10.csv)_

### planning_5x5_B1_H8 — 40 instances, budget 100000, cap 45.0s (wall 33.0s)

| config | solve% | mean nodes | vs PNS | 95% CI | p | vs PNS+TT | 95% CI | p | mean stored |
|---|---|---|---|---|---|---|---|---|---|
| PNS | 80.0% | 13933.8 | 1.0 | [1.0, 1.0] | 1.0 | 11.801 | [6.66, 20.918] | 0.0 | 457.7 |
| +data | 90.0% | 7545.4 | 0.249 | [0.164, 0.349] | 0.0 | 4.357 | [2.387, 7.716] | 0.0001 | 360.3 |
| PNS+TT | 100.0% | 272.8 | 0.085 | [0.048, 0.15] | 0.0 | 1.0 | [1.0, 1.0] | 1.0 | 392.1 |
| PNS+TT+data | 100.0% | 179.3 | 0.055 | [0.031, 0.097] | 0.0 | 0.67 | [0.611, 0.729] | 0.0 | 295.3 |
| ADDPNS+TT+data | 100.0% | 190.6 | 0.056 | [0.032, 0.099] | 0.0 | 0.701 | [0.643, 0.762] | 0.0 | 312.6 |
| df-pn | 100.0% | 441.9 | 0.154 | [0.086, 0.268] | 0.0 | 1.698 | [1.53, 1.916] | 0.0 | 283.3 |

**C1 headline** — data-driven initialization on the transposition-table substrate: nodes(PNS+TT+data)/nodes(PNS+TT) = **0.670** [0.611, 0.729], Wilcoxon p = 0.0000, n = 40 paired instances.

**Soundness by cross-configuration agreement**: 0 disagreement(s) among resolving configurations; 0 layered-DAG violation(s).

_(csv: tt_ablation_planning_5x5_B1_H8.csv)_

### planning_5x5_B2_H8 — 40 instances, budget 100000, cap 45.0s (wall 79.5s)

| config | solve% | mean nodes | vs PNS | 95% CI | p | vs PNS+TT | 95% CI | p | mean stored |
|---|---|---|---|---|---|---|---|---|---|
| PNS | 57.5% | 32587.8 | 1.0 | [1.0, 1.0] | 1.0 | 39.32 | [22.101, 69.563] | 0.0 | 926.7 |
| +data | 67.5% | 14011.6 | 0.398 | [0.329, 0.483] | 0.0 | 17.836 | [10.965, 28.132] | 0.0 | 873 |
| PNS+TT | 100.0% | 486.0 | 0.025 | [0.014, 0.045] | 0.0 | 1.0 | [1.0, 1.0] | 1.0 | 699.6 |
| PNS+TT+data | 100.0% | 412.7 | 0.019 | [0.011, 0.034] | 0.0 | 0.816 | [0.76, 0.875] | 0.0004 | 618.2 |
| ADDPNS+TT+data | 100.0% | 444.1 | 0.02 | [0.011, 0.036] | 0.0 | 0.871 | [0.815, 0.931] | 0.0198 | 660.7 |
| df-pn | 100.0% | 1161.5 | 0.06 | [0.034, 0.103] | 0.0 | 2.311 | [2.148, 2.487] | 0.0 | 537.3 |

**C1 headline** — data-driven initialization on the transposition-table substrate: nodes(PNS+TT+data)/nodes(PNS+TT) = **0.816** [0.760, 0.875], Wilcoxon p = 0.0004, n = 40 paired instances.

**Soundness by cross-configuration agreement**: 0 disagreement(s) among resolving configurations; 0 layered-DAG violation(s).

_(csv: tt_ablation_planning_5x5_B2_H8.csv)_

