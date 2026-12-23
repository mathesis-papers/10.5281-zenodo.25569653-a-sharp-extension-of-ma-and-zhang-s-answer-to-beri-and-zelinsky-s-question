# A sharp extension of Ma and Zhang's answer to Beri and Zelinsky's Question 5 on prime products

**Authors:** Haobo Ma, Wenlin Zhang

We sharpen Ma and Zhang's affirmative answer (30 November 2026, Proposition 3, doi:10.5281/zenodo.24673855) to Beri and Zelinsky's Question 5 (arXiv:2505.08160v2, §2, p. 8) by bounding the total correction with weighted Cauchy–Schwarz and counting residues modulo 30. Starting at any prime, replace each factor p/(p−1) by p/(p−1)+c/p². For c ≥ 0, the product first exceeds two strictly earlier at every start if and only if c exceeds the positive root of 8c²+358c−225=0. The start at three determines this root.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25569654](https://doi.org/10.5281/zenodo.25569654)
- Concept DOI: [https://doi.org/10.5281/zenodo.25569653](https://doi.org/10.5281/zenodo.25569653)
- License: CC-BY-4.0
- Version: 1
- Mathesis record: [beri-zelinsky-2025-norton-question-five-note](https://mathesis-omega-research.apps.chrono-ai.fun/papers/beri-zelinsky-2025-norton-question-five-note?version=1)

## How to cite

Haobo Ma, Wenlin Zhang (2026). A sharp extension of Ma and Zhang's answer to Beri and Zelinsky's Question 5 on prime products. Mathesis, version 1. https://doi.org/10.5281/zenodo.25569654

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/fca071cf48479747718d76e99737324269da6f70/D5/S3/Arith/Abundancy/BeriZelinskyQuestion5.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/fca071cf48479747718d76e99737324269da6f70/D5/S3/Arith/Abundancy/BeriZelinskyQuestion5.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
