# Complex quantum statistics from reciprocal information exchange

**Jared Tilton-Linder** · Research preprint · Version 3.0 · January 1, 2027

**Preprint:** [Hexagon:2701.00874v2](https://hexagonmath.org/2701.00874v2)

**[Read the paper (PDF, 67 pages)](Reciprocal-Exchange-v3.0.pdf)** · [LaTeX sources and verification files (ZIP)](Reciprocal-Exchange-v3.0-Source.zip) · [Lean 4 formalization of Theorem 5.1](ReciprocalExchange.lean)

Can two systems be forced to exhibit complex quantum statistics even when local measurements leave part of their joint state undetermined? This paper studies reversible interactions that let each system reveal every state difference of the other. It asks what follows when information invisible to all product measurements must remain invisible at one designated output during the exchange.

A second question concerns prediction. When does an observed family of interactions determine the results of later experiments involving local interventions in every compatible physical realization? Theorem 13.1 gives an exact criterion. In a two-qubit example, identical initial tables lead to opposite certain outcomes.

## Guide for readers

- **Pages 4–5** give a table comparing three prediction statements, a proof map and a notation guide.
- **Sections 2–4** introduce the operational assumptions and derive the ordered spaces and their matrix representation.
- **Sections 5–11** give the classification and derive the joint statistics and reversible dynamics. Theorem 5.1 states the matrix classification independently.
- **Sections 12–14** examine local interventions and hidden memory. These sections can be read independently using the probability tables as input.
- **Section 15** explains the scope of the reconstruction and gives examples with hidden joint information.
- **Appendix D** presents the alternative final argument for Theorem 5.1 used in the Lean formalization.

## Formal verification

The [Lean 4 supplement](https://github.com/jlinder8787/reciprocal-information-exchange/releases/tag/lean-v1.0.0) verifies the matrix classification in Theorem 5.1 under its formalized hypotheses. The operational reconstruction and intervention results remain outside the scope of the formalization.

The formalization was developed with assistance from OpenAI Codex. It requires Lean 4.19.0 and Mathlib v4.19.0. Page 65 explains the correspondence between the manuscript and the Lean declarations. The source ZIP includes the Lean file, its checksum, an exact-arithmetic Python script for selected examples and instructions for reproducing the checks.

## Version history

- **Version 3.0** adds the alternative proof in Appendix D, expands several proofs and clarifies the relationship to Yangcheng Li’s work, including the distinction between the criterion for a fixed realization and the uniform result in Theorem 13.1.
- **Version 2** was originally released on [GitHub on December 31, 2026](https://github.com/jlinder8787/reciprocal-information-exchange/releases/tag/v2.0) and posted on [Hexagon on January 1, 2027](https://hexagonmath.org/2701.00874v1).

The manuscript has not undergone formal peer review. The AI disclosure appears on page 65 of version 3.0. Corrections, counterexamples and pointers to related work are welcome through [GitHub Issues](https://github.com/jlinder8787/reciprocal-information-exchange/issues).
