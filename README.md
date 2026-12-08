# football-quant-research
Mathematical modelling and quantitative research in football

# Football Quantitative Research

**Mathematical modelling of football event and passing-network dynamics**

## Overview

This project investigates whether mathematical representations of football dynamics can provide additional predictive information beyond a baseline model.

The research combines temporal modelling, spectral graph analysis, differential geometry, optimal transport, stochastic regime-switching models, and state-space methods.

The project is structured around five mathematical blocks, developed and evaluated individually before being combined into a unified feature representation.

The main objective is to evaluate these representations under a fixed out-of-sample validation framework, distinguishing mathematical validity from predictive performance.

## Research question

Can a unified mathematical representation of football dynamics provide robust out-of-sample predictive information beyond a baseline model?

The evaluation considers both event-related targets and changes in passing-network structure.

The research does not assume that mathematical complexity necessarily leads to predictive improvement. Each block and the integrated system are evaluated empirically.

## Mathematical framework

The system consists of five blocks.

### Block 1 — Temporal–Spectral Ownership

- Weibull temporal modelling
- Fan–Chung spectral graph analysis
- CARLIN ownership transformation

This block combines temporal characteristics of team activity with spectral representations of passing-network structure.

### Block 2 — Differential Geometry / Pressure

- Trajectory smoothing
- Pressure covariance
- Metric tensor construction
- Determinant-based geometric features
- Hierarchical modelling

This block constructs a geometric representation of spatial and pressure-related structure from event data.

### Block 3 — Optimal Transport

- Wasserstein distance
- Cost geometry
- Sinkhorn algorithm
- Log-domain stabilization
- Entropic annealing

This block uses optimal transport to represent differences between spatial or tactical distributions.

### Block 4 — Regime-Switching Stochastic Models

- Gaussian Hidden Markov Models
- Baum–Welch estimation
- Viterbi decoding
- Vasicek / Ornstein–Uhlenbeck dynamics
- Regime-switching coupling

This block models latent regimes and stochastic dynamics within football processes.

### Block 5 — State-Space Models

- Local Linear Trend
- Robust and adaptive Kalman filtering
- Rauch–Tung–Striebel smoothing

This block estimates evolving latent processes from noisy observations.

## Integrated system

The five blocks are combined into a unified feature representation containing **91 features**.

The integrated experiment compares:

- **Baseline:** M1
- **Full system:** M1 + features from Blocks 1–5

The individual blocks were developed and evaluated before the integrated experiment.

## Dataset

The experimental dataset contains:

| Quantity | Value |
|---|---:|
| Team-time observations | 37,456 |
| Matches | 1,000 |
| Teams | 149 |

The validation design separates 850 development matches from a frozen chronological holdout of 150 matches.

The holdout period covers 17 February 2024 to 15 July 2024.

Raw data are not included in this repository. Data access and preprocessing requirements will be documented separately.

## Validation framework

The integrated system was evaluated using a predefined protocol:

- 7 fixed prediction targets
- 5 expanding chronological development folds
- 850 development matches
- 150-match frozen holdout
- 1,000 match-block permutations
- Holm correction across the 7 targets
- 8 leakage cutoffs
- No target-specific tuning

The robust-increment criterion requires:

1. Positive gains across all five development folds
2. Mean fold gain greater than 1%
3. Pooled out-of-sample gain greater than 1%
4. Statistical significance after Holm correction
5. Positive gain on the frozen holdout

A target that does not satisfy the predefined criterion is reported as **NO ROBUST INCREMENT**.

## Integrated results

The integrated system demonstrated robust predictive support for two network-structure targets.

| Prediction target | Mean walk-forward gain | Frozen holdout gain | Result |
|---|---:|---:|---|
| Team event rate | +0.065% | +0.341% | No robust increment |
| Team shots | +0.011% | +0.138% | No robust increment |
| Team shots on target | −0.145% | +0.030% | No robust increment |
| Team goal | −0.153% | +0.000% | No robust increment |
| Any goal | +0.015% | +0.020% | No robust increment |
| Network λ₂ change | +11.803% | +11.349% | Robust support |
| Network stationary entropy change | +24.071% | +20.506% | Robust support |

Gains are reported as percentage improvements in RMSE relative to the baseline; positive values indicate lower prediction error.

The strongest improvements were observed for changes in passing-network structure rather than direct event or goal-related targets.

The integrated system therefore achieved robust support for **2 of the 7 predefined targets**.

## Interpretation

The results suggest that the mathematical feature representation contains predictive information about the evolution of certain passing-network properties within the evaluated dataset and validation design.

The results do not establish that the features cause tactical changes, that the models generalize to all competitions or match contexts, or that the system has betting profitability.

Predictive performance and economic value require separate evaluation.

## Repository structure

```text
football-quant-research/
├── src/             # Mathematical implementations
├── tests/           # Component and block validation
├── experiments/     # Integrated and out-of-sample experiments
├── docs/            # Research and mathematical documentation
├── reports/         # Experimental reports and results
├── README.md
├── requirements.txt
└── .gitignore
```

The final repository layout and reproduction instructions will be updated after the codebase has been organized.

## Limitations

- The study uses event-level data rather than continuous tracking data.
- Feature availability varies across blocks.
- Results are specific to the dataset and validation design used.
- Synthetic and component-level validation do not establish predictive usefulness.
- The frozen holdout is part of this study and is not an independent external replication.
- Economic value has not been evaluated.

## Research status

This repository presents an independent football quantitative research project.

The current integrated experiment provides robust predictive support for two network-dynamics targets. Further work is required to evaluate external generalization and potential economic value.
