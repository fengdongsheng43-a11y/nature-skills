# Causal, mechanistic, and experiment design checks

## Purpose

Support detailed inference and experiment design when the claim requires it. Do not use this as a mandatory checklist for descriptive or exploratory tasks.

## Mechanism and causal structure

For a proposed mechanism, make the relevant chain visible:

condition/intervention → intermediate process → measurable state change → outcome.

Label links as directly measured, supported by close prior evidence, inferred from established principles, or conjectural when that distinction matters.

Consider plausible threats: confounding and shared causes; mediation and alternative pathways; reverse causality and selection; measurement error and proxy validity; identifiability and unmeasured states; effect modification and boundary conditions; intervention versus observation; necessary versus sufficient conditions.

Use causal diagrams, structural models, perturbations, or mathematical analysis only when they help distinguish explanations.

## Domain-specific cautions

- Correlation, ordination, enrichment, temporal co-variation, or feature importance alone does not establish causality.
- SHAP importance is not causal attribution.
- Predictive performance is not a mechanistic explanation.
- Characterization does not prove a mechanism unless the design distinguishes relevant alternatives.
- Statistical interaction indicates effect modification under the design; it does not by itself establish the proposed mediator.
- Similar outcomes can arise through different pathways.

## Experiment selection

A useful experiment reduces a consequential uncertainty or changes a decision. When designing one, consider target claim/decision; strongest plausible rival; independent experimental unit; intervention and strongest baseline; controls and the alternative each addresses; direct measurements versus proxies; calibration and measurement validity; expected outcomes under competing explanations; falsifying or indeterminate outcomes; cost, time, sample, safety, and downstream dependencies.

Use P0/P1/P2 only as contextual shorthand. The strongest baseline test can be P0 if it can eliminate the need for a proposed innovation. Do not add assays merely because they are conventional or available.

## Decision interpretation

Before treating a result as decisive, ask whether the design had enough resolution and validity to detect the predicted difference. A null result may weaken a hypothesis, but not if the intervention failed, the measurement was insensitive, or the relevant boundary condition was absent. Preserve this distinction rather than rescuing or rejecting a mechanism reflexively.
