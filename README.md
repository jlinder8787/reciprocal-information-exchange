# Complex quantum statistics from reciprocal information exchange

**Preprint:** [Hexagon:2701.00874v1](https://hexagonmath.org/2701.00874v1)

**Originally released on GitHub:** December 31, 2026

**Published on Hexagon:** January 1, 2027

**Formal verification:** [Lean 4 formalization of Theorem 5.1](https://github.com/jlinder8787/reciprocal-information-exchange/releases/tag/lean-v1.0.0)

**Jared Tilton-Linder** · Research preprint · Version 2

**[Read the paper (PDF, 56 pages)](./Reciprocal-Exchange-v2.pdf)**

Can two systems be forced to exhibit complex quantum statistics even when local measurements leave part of their joint state undetermined?

This paper studies reversible interactions that let each system reveal every state difference of the other. It asks what follows when information invisible to all product measurements must remain invisible at one designated output during the exchange.

A second question concerns prediction. If two preparations agree on every product probability today, will they still agree after a local intervention and further interaction? The paper gives an exact criterion and a two-qubit example in which the same initial probabilities lead to opposite certain outcomes.

## Formal verification

[Lean 4 formalization of Theorem 5.1](./ReciprocalExchange.lean)

The matrix classification theorem (Theorem 5.1) and its
supporting results have been formally verified in Lean 4.
The formalization includes an alternative proof of the
higher-rank case.

The verification covers Theorem 5.1 under its formalized
hypotheses. Verification of the entire operational
reconstruction remains outstanding.

The formalization was developed with assistance from
OpenAI Codex.

Requires Lean 4.19.0 and Mathlib v4.19.0.
Verification instructions are included in the source file.

## Guide for readers

- **Sections 2–4** introduce the operational assumptions and derive the ordered spaces and their matrix representation.
- **Sections 5–11** give the classification and derive the joint statistics and reversible dynamics. Theorem 5.1 states the matrix classification independently.
- **Sections 12–14** examine local interventions and hidden memory. These sections can be read independently using the probability tables as input.

The manuscript has not undergone formal peer review. An AI disclosure appears on page 54. Corrections, counterexamples and pointers to related work are welcome through GitHub Issues.
