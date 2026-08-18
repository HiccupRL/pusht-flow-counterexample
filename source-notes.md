# Source and QA notes

## Reporting job

- Question: do the local Push-T results provide a counterexample to the multimodality and MIP-performance claims made in *Much Ado About Noising*?
- Audience: technical readers in robot learning and imitation learning.
- Scope: paper-standard low-dimensional Push-T, matched residual-MLP policies, five training seeds, local evaluation snapshot dated 17 August 2026.
- Decision-useful answer: the results reject the universal form of the absence-of-modes claim and do not reproduce MIP≈Flow, while leaving the causal contribution of sampled multimodality unresolved.

## Required-structure map

- Technical summary: hero verdict and headline metrics.
- Key findings with visual evidence: fixed-observation, video, performance and noise-probe sections.
- Scope, data and metric definitions: Experimental design section and table captions.
- Methodology and model specification: Experimental design cards and expandable MIP formula block.
- Limitations, uncertainty and robustness: narrowing result, conclusion boundary and validation evidence.
- Recommended next step and further question: exact author-checkpoint reproduction in the conclusion.

## Chart map

- Fixed-observation evidence: `mip_multimodality_summary.png`; comparison/composition; fields are cross-state side counts, two-sided cell rates and quality; supports the distinction between cross-state diversity and conditional branching.
- Action-space evidence: `fixed_observation_initial_action_pca.png`; relationship/projection; initial 16×2 action chunks labelled by physical contact side; supports the claim that branching begins in the first predicted chunk.
- Cell-level robustness: `fixed_state_side_balance_heatmap.png`; matrix; model seed × environment seed with left/right balance; supports cross-cell robustness.
- Closed-loop performance: `mip_policy_comparison.png`; comparison and uncertainty; policy score, confidence interval, strict success and computation; supports the MIP–Flow quality gap.
- Noise stress test: `mip_noise_scale_sensitivity.png`; comparison; noise scale, two-sided cell count and quality; supports the branching–quality trade-off.
- Palette policy: hard two-root cap plus neutrals, inherited from the validated experiment figures. Distinction is also carried by labels, ordering, symbols and exact tables.

## Validation assessment

Overall: **Share with caveats**.

- Verified: all reported fixed-state counts, initial-action uniqueness values, paper scores and paired differences match the saved summaries and prior raw-row recomputation.
- Verified: the fixed-state validation report independently checks 5,760 rows, exact reset states, trajectory archives and action uniqueness.
- Verified: every local asset and download referenced by `index.html` exists in `docs/`.
- Required caveat: ambiguity-screen states were selected deliberately and do not estimate the prevalence of multimodality in the full reset distribution.
- Required caveat: local models use a matched residual MLP, not every backbone and training detail reported by the paper authors.
- Required caveat: zero-noise Flow is statistically unresolved against normal-noise Flow on the primary score, so the study does not establish that sampled diversity causes the average performance gap.
- Rendering limitation: no Chromium, Firefox or Node-compatible runtime is installed in the container. Final browser rendering could not be automated; HTML semantics, asset references, image dimensions and data consistency were checked statically.

## Primary external source

Pan et al., *Much Ado About Noising: Dispelling the Myths of Generative Robotic Control*, arXiv:2512.01809 (2025), particularly §§3.2 and 4, Fig. 3 and Eqs. 4.4–4.5.

