---
title: "The aggregator's contract design problem in the electricity demand response market"
authors: Daeho Kim, Dong Gu Choi
year: 2023
doi: 10.1007/s12351-023-00753-1
category: game-theory
pdf_path: /home/user/LLM_WIKI/papers/kim-2023-aggregators-contract-design-problem.pdf
pdf_filename: kim-2023-aggregators-contract-design-problem.pdf
source_collection: external
---

## One-line Summary
Formulates the demand response aggregator's contract design as a principal-agent problem under two-dimensional asymmetric information (DR potential and disutility level) and derives optimal contract structures.

## 1. Document Information
- **Journal**: Operational Research (2023) 23:8
- **Affiliation**: Department of Industrial and Management Engineering, POSTECH
- **Received**: June 2021 / **Accepted**: December 2022

## 2. Key Contributions
1. Identifies the two-level supply chain structure of the Demand Response Aggregator (DRA) business model: contract level and operation level.
2. Formulates the DRA's profit-maximizing contract design as a principal-agent (Stackelberg) model under asymmetric information.
3. Analyzes the independent effects of two pieces of private customer information: **DR potential** (x̄) and **disutility level** (θ).
4. Derives and compares four contract types: benchmark, separating with asymmetric information, pooling, and separating with non-participating option.
5. Shows that when customers accurately know their own type, the DRA can use a menu of contracts to extract DR potential information without paying informational rent.

## 3. Methodology and Architecture

### Setting
- One DRA (principal) faces a heterogeneous population of customers (agents).
- Customers have two pieces of private information:
  - **DR potential** (x̄): maximum possible load reduction
  - **Disutility level** (θ): cost of load curtailment; low θ = easier to curtail
- DRA offers a contract specifying an **incentive-sharing ratio** (α) and a **required reduction** (x).
- Customer profit: αpx − θ(x² + x); DRA profit: p(1−α)x·π

### Contract Types Analyzed
| Contract | Description |
|---|---|
| **Benchmark** | Full information; DRA knows both θ and x̄ |
| **Separating (asymmetric info)** | Menu of contracts; customers self-select by disutility type |
| **Pooling** | Same contract offered to all customers |
| **Separating with non-participating option** | DRA excludes high-θ customers to eliminate information rent |

### Optimization Structure
- DRA maximizes expected profit subject to:
  - **Individual Rationality (IR)**: each customer type earns non-negative utility
  - **Incentive Compatibility (IC)**: each type prefers the contract designed for them
- Solved via KKT conditions; Lagrangian analysis yields closed-form solutions for each case.

### Two-dimensional Extension
- Combines asymmetric information on both θ and x̄ simultaneously.
- Low-x̄ customers can misreport their DR potential; the DRA uses the contract menu to induce truthful revelation.

## 4. Key Results and Benchmarks

### Lemma 1 (Benchmark)
Under full information: x*_l > x*_h and α*_l < α*_h. Lower-disutility customers are assigned more reduction with a lower incentive ratio.

### Lemma 2 (Separating, disutility asymmetry)
Low-θ customers receive a higher incentive ratio than in the benchmark — this surplus is the **information rent**. The DRA's profit decreases.

### Proposition 1
Under optimal separating contracts, x*_l ≥ x*_h always holds. The ordering of α*_l vs α*_h depends on parameter values.

### Corollary 1
Low-θ customers always obtain positive information rent. The DRA cannot fully recover this loss.

### Proposition 2
Separating contracts with asymmetric information **dominate** both pooling and separating-with-non-participating-option contracts in terms of DRA profit.

### DR Potential Extension (Proposition 3)
When customers accurately know their DR potential: the DRA can design a separating contract menu that induces truthful revelation of x̄ **without paying informational rent**. Customers choose the contract matching their actual potential.

### Proposition 4 (Wrong self-knowledge)
When customers have inaccurate beliefs about their own DR potential, the DRA incurs profit loss. Loss worsens when the proportion of low-DR-potential customers with wrong beliefs is large — in this case, a pooling contract may outperform.

## 5. Limitations and Future Work
- Binary type space (two θ types, two x̄ types); extension to continuum of types is future work.
- Specific quadratic disutility function assumed; relaxation is suggested.
- Empirical validation needed as DRA datasets become available.
- Market design extension: competition among multiple aggregators.

## 6. Related Work
- **Nekouei et al. (2015)**: DRA business model overview; Stackelberg game between DRA and generators.
- **Campaigne & Oren (2016)**, **Daniels & Lobel (2014)**: DRA intermediary role.
- **Iyer et al. (2005)**, **Crama et al. (2008)**: Principal-agent model as special case of Stackelberg game.
- **Mitridati et al. (2019)**: Market design for demand response.

## 7. Glossary
- **DRA (Demand Response Aggregator)**: Third-party intermediary grouping customers to sell combined load reductions to electricity markets.
- **DR potential (x̄)**: Maximum load reduction a customer can achieve.
- **Disutility level (θ)**: Customer's marginal cost of load curtailment; low θ = willing to curtail more.
- **Incentive-sharing ratio (α)**: Fraction of market incentive payment passed from DRA to customer.
- **Information rent**: Extra profit a customer extracts by exploiting private information; a cost to the principal.
- **IC constraint**: Ensures each agent type prefers their designated contract over the other.
- **IR constraint**: Ensures each agent type earns non-negative utility (participation condition).
- **CBL (Customer Baseline Load)**: Reference consumption level used to measure actual demand reduction.
- **SMP (System Marginal Price)**: Market-clearing electricity price used to value load reductions.
- **NBTP (Net Benefit Test Price)**: Minimum bid price threshold for DR to be considered market-beneficial.
