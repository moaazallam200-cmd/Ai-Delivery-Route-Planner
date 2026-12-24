# AI-Based Delivery Route Planner (NN + CSP + A* Search)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1fSPZHE6VOvyLFl-njRbN0w1kuQnw0yGS?ouid=103164083284769835360)

![Project Title Card](screenshots/01_title_card.png)

## Overview
A self-contained, 3,200+ line modular AI engineering project that solves **urban delivery routing with learned travel times**. It replaces static distance estimates with a trained neural network (`TravelTimeMLP`) fed into a cooperative **Constraint Satisfaction Problem (CSP) van-assignment solver** and **A\* per-van stop ordering** engine.

## Architecture (9 Modular Components)
1. **`make_data.py`** — Reproducible 20-zone NYC TLC dataset generator (`300,000` trips, `SEED = 42`).
2. **`data.py`** — Leakage-free 51-D feature preprocessing (`171,472` train / `42,991` val / `85,537` test).
3. **`nn.py`** — `TravelTimeMLP` (`51 → 64 → 32 → 1`) benchmarked against historical average and distance baselines.
4. **`csp.py`** — Switchable CSP van assignment solver supporting `BT`, `FC`, `AC-3` with `MRV` / Degree heuristics.
5. **`search.py`** — Stop-ordering search comparing `A*`, `UCS`, `Greedy`, and exact Brute Force verification.
6. **`integration.py`** — Closed-loop cooperative planner (`NN → CSP → Search`) with real-world replay simulation.
7. **`tests.py`** — Automated **11-test verification suite** covering normal, edge, and impossible-constraint scenarios.
8. **`eval.py`** — Multi-seed experimental evaluation suite and ablation tables.
9. **`run_demo.py`** — End-to-end live dispatch demonstration and 5 high-resolution figures.

## Key Verified Results

| Model / Module | MAE (min) | RMSE (min) | R² Score |
| --- | --- | --- | --- |
| **TravelTimeMLP (51→64→32→1)** | **4.198** | **6.475** | **0.9271** |
| Historical Average Baseline | 6.395 | 9.395 | 0.8466 |
| Distance-Based Baseline | 7.865 | 10.732 | 0.7999 |

- **Real-world replay simulation (NN ON):** Planned Cost = `940.0 min`, **19/20 (95.0%) on-time**, Mean Lateness = **`0.70 min`**.
- **Automated testing:** **11/11 unit tests passed in 0.170s** (including graceful diagnostics for unreachable depots, 4-clique over-constraint, and fleet capacity overflow).

![Route Planner Visual](screenshots/02_results_visual.png)

## Repository Structure
```
02-ai-delivery-route-planner/
├── ai_delivery_route_planner.ipynb   # Complete 9-module Colab edition
├── README.md
├── requirements.txt
├── FREELANCE_DESCRIPTION.md
└── screenshots/
    ├── 01_title_card.png
    └── 02_results_visual.png
```
