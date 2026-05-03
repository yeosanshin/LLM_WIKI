---
title: "The aggregator's contract design problem in the electricity demand response market"
authors: Daeho Kim, Dong Gu Choi
year: 2023
doi: 10.1007/s12351-023-00753-1
source: kim-2023-aggregators-contract-design-problem.md
category: game-theory
pdf_path: /home/user/LLM_WIKI/papers/kim-2023-aggregators-contract-design-problem.pdf
pdf_filename: kim-2023-aggregators-contract-design-problem.pdf
source_collection: external
tags: [principal-agent, contract-design, demand-response, asymmetric-information, mechanism-design, stackelberg]
---

## Summary
This paper studies how a Demand Response Aggregator (DRA) should design contracts to maximize profit when customers have private information about their own load-reduction capability (DR potential) and their cost of curtailment (disutility level). Using a principal-agent framework, the paper derives optimal contract menus and shows that separating contracts dominate alternative designs.

## Key Contributions
- **Two-dimensional adverse selection**: Simultaneously models private information on DR potential and disutility — richer than single-dimensional principal-agent models.
- **Menu of contracts beats pooling**: Separating contracts always yield higher DRA profit than pooling or exclusion contracts.
- **No rent for DR potential**: When customers accurately know their own type, the DRA can elicit truthful revelation of DR potential without paying any informational rent — only disutility asymmetry generates rent.
- **Wrong self-knowledge hurts both sides**: If customers misreport because they genuinely don't know their own type, DRA profit loss can make pooling preferable.

## Methodology

### Model Setup
- **Principal**: DRA maximizes profit `p(1−α)x·π`
- **Agent**: Customer with disutility `θ(x² + x)`, earns `αpx − θ(x² + x)`
- **Contract**: `{α, x}` — incentive-sharing ratio and required demand reduction
- **Private info**: disutility type `θ ∈ {θ_l, θ_h}` (θ_l < θ_h) and DR potential `x̄`

### Constraints
- **IR** (Individual Rationality): customer earns ≥ 0
- **IC** (Incentive Compatibility): each type prefers their own contract

### Solution Method
KKT conditions on the Lagrangian; closed-form solutions derived case-by-case based on whether capacity constraints bind.

## Results

| Contract type | DRA profit | Information rent to customer |
|---|---|---|
| Benchmark (full info) | Highest | None |
| Separating (asymmetric θ) | 2nd | Low-θ customers earn rent |
| Pooling | 3rd | Low-θ customers earn rent |
| Separating (non-participating) | 4th | None (high-θ excluded) |

**Key insight**: Low-disutility (θ_l) customers can mimic high-disutility customers to get a better deal. The DRA must bribe them not to — this is the information rent. For DR potential, a well-designed menu eliminates rent entirely if customers know their own type.

## Related Papers
- [[concepts/principal-agent-model]] — foundational framework used here
- [[concepts/mechanism-design]] — broader theory; IC + IR constraints
- [[energy-systems/demand-response-overview]] — background on DR programs and DRA business models
