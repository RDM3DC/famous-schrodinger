# Schrödinger Equation

*Madelung + Phase-Lift real-valued split*

**ID:** `famous-schrodinger`  
**Tier:** famous  
**Units:** OK  
**Theory:** PASS  

## Equation

$$
\partial_t\rho+\nabla\cdot(\rho\,\mathbf v)=0,\quad \hbar\,\partial_t\phi+\tfrac{m}{2}\mathbf v^2+V+Q[\rho]=0
$$

## Description

Schrödinger's equation rewritten via the Madelung decomposition with Phase-Lift: the complex wave function splits into a continuity equation for probability density ρ and a Hamilton–Jacobi equation for lifted phase φ, eliminating the imaginary unit entirely.

## Assumptions

- ρ > 0 everywhere so Q[ρ] is well-defined (no nodes).
- Phase-Lift variable θ_R maps bijectively to φ over the domain.
- The decomposition is exact when ψ ≠ 0.

## Repository Structure

```
images/       # Visualizations, plots, diagrams
derivations/  # Step-by-step derivations and proofs
simulations/  # Computational models and code
data/         # Numerical data, experimental results
notes/        # Research notes and references
```

## Links

- [TopEquations Leaderboard](https://rdm3dc.github.io/TopEquations/leaderboard.html)
- [TopEquations Main Repo](https://github.com/RDM3DC/TopEquations)
- [Certificates](https://rdm3dc.github.io/TopEquations/certificates.html)

---
*Part of the [TopEquations](https://github.com/RDM3DC/TopEquations) project.*
