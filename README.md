# Multi-Objective Interrail Route Optimization (MOILS vs. EDA)

A metaheuristic optimization framework solving a constrained **Multi-Objective Orienteering Problem** (*Interrail Planning Problem*) across 51 European cities, paired with non-parametric **Bayesian statistical benchmarking** in R.

## Problem Formulation
Given a network of 900 scheduled train connections across 51 European cities (22 countries) over a 15-day window, the goal is to find an optimal itinerary vector $x \in \{0,1\}^m$ that simultaneously:
1. **Maximizes** the number of target cities visited ($f(x)$).
2. **Minimizes** the number of non-target transfers ($g(x)$).

**Constraints:**
- Fixed origin and return hub (Hendaye).
- Spatial and temporal continuity between consecutive trains (stochastic travel times modeled via normal distributions).
- Minimum **48-hour stay** required at each target city (duplicate visits count as transfers).

## Algorithms Implemented
- **MOILS (Multi-Objective Iterated Local Search):** Uses a 70% intensification / 30% diversification selection balance, target-insertion route expansion, bit-flip local perturbation, a BFS-based greedy feasibility repair operator, and an unbounded Pareto dominance archive.
- **EDA (Estimation of Distribution Algorithm):** PBIL-style probabilistic search sampling from a univariate probability vector ($P_{\text{init}} = 0.05$, $\alpha = 0.3$, top 20% elite selection) paired with the greedy repair operator to guarantee valid itineraries.

## Experimental Setup & Key Results
Both algorithms were evaluated under an identical computational budget (**2,000 evaluations**, 10 independent seeds across map sizes of 25, 35, 45, and 51 cities with 15 target cities):

| Criterion | MOILS | EDA |
| :--- | :--- | :--- |
| **Computational Cost (Scaling)** | Scales efficiently (~22–38s avg) | Higher runtime growth (~80–162s avg) |
| **Solution Stability (Gap Variance)** | Moderate variance on medium maps | Higher stability (tighter gap distribution) |
| **Bayesian Signed-Rank Test (ROPE ±1%)** | $P(\text{MOILS}) = 0.000$ | $P(\text{EDA}) = 0.009$, **$P(\text{ROPE}) = 0.991$** (practical equivalence) |

### Visual Analysis

![Pareto Front and Objective Conflict](assets/pareto_front.png)
*Empirical Pareto frontier (original Basque labels — X-axis: non-target transfers to minimize; Y-axis: target cities visited to maximize).*

![Quality and Runtime Scaling Comparison](assets/scaling_comparison.png)
*Scaling comparison across map sizes of 25–51 cities (left: target cities visited; right: runtime in seconds for MOILS vs. EDA).*

![Normalized Gap Distribution Boxplot](assets/gap_boxplot.png)
*Normalized deviation (gap) relative to the best-known solution per instance across map sizes (lower is better).*

![Bayesian Simplex Plot](assets/bayesian_simplex.png)
*Bayesian signed-rank test Simplex plot (ROPE = ±1%): 99.1% posterior probability mass within the Region of Practical Equivalence.*

## Repository Structure
- `optimization_experiments.ipynb` — Python implementation of `TrainInstance`, `Solution`, `MOILS_Interrail`, `EDA_Interrail`, Pareto front exploration, and scaling benchmark.
- `bayesian_analysis.ipynb` — R notebook running normalized gap boxplots and the Bayesian signed-rank test (`scmamp`).
- `data/` — Raw benchmark results (`interrail_benchmark_results.csv`) and pre-formatted CSV tables (`results_moils.csv`, `results_eda.csv`, `best_known_results.csv`) for direct R reproducibility.
- `docs/Interrail_Planning_Problem_eu.pdf` — Full 4-page technical paper (in Basque).
- `assets/` — Experimental figures (Pareto frontier, scaling curves, gap boxplot, Bayesian Simplex plot).

## Technical Report
The full 4-page academic report detailing the mathematical formulation, experimental methodology, and statistical analysis is available in Basque: [Full Report (PDF, Basque)](docs/Interrail_Planning_Problem_eu.pdf).

## Tech Stack
- **Optimization & Simulation:** Python (`numpy`, `pandas`, `matplotlib`, `seaborn`)
- **Statistical & Bayesian Analysis:** R (`scmamp`, `MCMCpack`, `geometry`, `ggplot2`)

## Credits
Developed as a collaborative academic project at the University of the Basque Country (UPV/EHU) by **Ekain Askasibar** and **Aritz Fontan**.
