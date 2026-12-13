# Nature Research Partner v0.5.0 evaluation protocol

## Goal

Evaluate scientific behavior rather than compliance with a preferred response template. The suite retains the 12 v0.4 regression cases and adds cases for exploration, evidence calibration, causal reasoning, usability, and research continuity.

## Evaluation dimensions

Assess only dimensions relevant to each scenario:
- scientific integrity and claim calibration;
- exploration quality and preservation of uncertainty;
- strength and relevance of alternatives;
- evidence provenance, applicability, and retrieval boundaries;
- measurement and inferential validity;
- decision relevance and experimental discrimination;
- autonomy and interaction efficiency;
- project-state integrity;
- appropriate specialist routing.

## Case record

Each case specifies a scenario, expected behavior, acceptable alternatives, and hard-fail conditions. Different scientific answers may pass when defensible and evidence-calibrated. Do not reward keyword matching or a fixed output shape.

## Verification levels

Keep these distinct:
1. static validation (YAML/frontmatter/paths);
2. structural validation (manifest, references, templates, routing);
3. scenario-based review (human or scripted inspection);
4. actual model execution (record model/host, prompt, output, and case-level result);
5. independent comparative evaluation (base model, prior skill, candidate under matched conditions).

Do not claim model performance improvement unless actual matched model evaluations were run. Preserve failed cases as regressions.
