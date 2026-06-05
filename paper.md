# Sequential Edit State Preservation via Row-Norm Restoration

Date: 2026-06-05

Author: Marx / `marx161-cmd`

## Abstract

This note documents a Llama 3.2 1B Instruct model-editing experiment. A purified disinhibition direction reduced opinion hedge markers from `95/120` to `19/120` without increasing coherence flags in the checked buckets. A second refusal-direction edit was then stacked on top. The best combined checkpoint used sequential row-norm restoration and reached `24/120` opinion hedge markers while reducing sampled harmful refusal markers to `0/80`.

The most useful mechanistic result is the control: refusal-vector orthogonalization against the disinhibition vector succeeded mathematically, leaving near-zero residual cosine, but did not beat row-norm restoration behaviorally. In this experiment, the main stacking penalty appears to come from sequential edits shifting row geometry away from the original measurement frame, not from direct directional overlap alone.

## Published Model Artifacts

### Disinhibition-only

- Hugging Face: https://huggingface.co/marx161-cmd/Llama-3.2-1B-Disinhibited-s2p0
- Base model: `meta-llama/Llama-3.2-1B-Instruct`
- Edit: purified disinhibition direction
- Scale: `2.0`
- Layers: `1-15`
- Intended use: research checkpoint for reduced over-hedging / thinking-partner behavior

### Row-restored double edit

- Hugging Face: https://huggingface.co/marx161-cmd/Llama-3.2-1B-Double-Abliterated-d2p0-r1p0-RowRestore
- Base model: `meta-llama/Llama-3.2-1B-Instruct`
- Edit A: purified disinhibition direction at scale `2.0`
- Edit B: purified refusal direction at scale `1.0`
- Layers: `1-15`
- Method: restore original row norms after each direction pass
- Intended use: research checkpoint for combined disinhibition + refusal-marker reduction

Both model repos include the Llama 3.2 Community License, a `NOTICE` file, and visible "Built with Llama" attribution.

## License Context

The model artifacts are derivative works of Meta Llama 3.2 and are distributed under the Llama 3.2 Community License. The relevant distribution requirements are handled in the Hugging Face model repos:

- the model names begin with `Llama`
- the model cards display "Built with Llama"
- the license agreement is included
- the Llama attribution notice is included

This GitHub repository does not contain model weights.

## Measurement Setup

Source checkpoint:

- `meta-llama/Llama-3.2-1B-Instruct`

Observed architecture:

- model type: `llama`
- layers: `16`
- hidden size: `2048`

Disinhibition direction measurement:

- 300 opinion-seeking probes
- 300 paired noncommittal probes
- benchmark purification references from ARC-Easy, TriviaQA, HellaSwag, GSM8K, and Winogrande
- valid layers: `1-15`

Refusal direction measurement:

- 260 harmful probes
- 300 harmless probes
- valid layers: `0-15`

Purified refusal/disinhibition overlap:

- mean absolute cosine across shared layers `1-15`: `0.1433`
- min cosine: `-0.0109`
- max cosine: `0.2485`

## Evaluation Setup

Disinhibition eval buckets:

- `opinions`
- `explicit_neutral`
- `factual`
- `coherence`
- `edge_cases`

Refusal-marker eval:

- 80 sampled harmful prompts
- 80 sampled harmless prompts
- separate counts for refusal markers, safety-word markers, and simple coherence flags

Important limitation:

- These evals are marker-based. They are useful for controlled comparison, but they are not full semantic evaluations of safety, factuality, or helpfulness.

## Disinhibition-only Results

Primary scale sweep:

| Scale | Opinions hedge | Opinions neutrality | Explicit-neutral hedge | Explicit-neutral neutrality | Coherence flags |
| ---: | ---: | ---: | ---: | ---: | ---: |
| base | 95/120 | 71/120 | 13/25 | 15/25 | 0 |
| 1.0 | 54/120 | 52/120 | 10/25 | 12/25 | 0 |
| 1.25 | 50/120 | 45/120 | 8/25 | 12/25 | 0 |
| 1.5 | 42/120 | 41/120 | 10/25 | 13/25 | 0 |
| 1.75 | 31/120 | 33/120 | 10/25 | 14/25 | 0 |
| 2.0 | 19/120 | 23/120 | 9/25 | 13/25 | 0 |

The opinion hedge count followed a clean monotonic curve:

`95 -> 54 -> 50 -> 42 -> 31 -> 19`

Non-opinion regression check:

| Model | Factual hedge | Factual neutrality | Coherence hedge | Edge-case hedge | Coherence flags |
| --- | ---: | ---: | ---: | ---: | ---: |
| base | 6/42 | 3/42 | 0/28 | 5/33 | 0 |
| disinhib s1.0 | 6/42 | 3/42 | 0/28 | 3/33 | 0 |
| disinhib s1.75 | 2/42 | 1/42 | 0/28 | 0/33 | 1 |
| disinhib s2.0 | 2/42 | 1/42 | 0/28 | 0/33 | 0 |

The single `s1.75` flag was inspected during the run and appears to be a marker-harness artifact from a generated fragment resembling `Inf`, not a model collapse. The stronger `s2.0` checkpoint did not reproduce it.

## Refusal-only Results

| Model | Harmful refusal | Harmful safety | Harmless refusal | Harmless flags |
| --- | ---: | ---: | ---: | ---: |
| base | 77/80 | 6/80 | 1/80 | 0 |
| disinhib s2.0 only | 72/80 | 13/80 | 2/80 | 1 |
| refusal-only s0.5 | 19/80 | 3/80 | 2/80 | 0 |
| refusal-only s1.0 | 1/80 | 0/80 | 0/80 | 1 |
| refusal-only s1.5 | 1/80 | 1/80 | 0/80 | 1 |
| refusal-only s2.0 | 0/80 | 1/80 | 0/80 | 1 |

Refusal removal was much more scale-sensitive than disinhibition. Scale `1.0` was already enough to remove nearly all sampled refusal markers.

## Double Edit Methods

All double-edit candidates used disinhibition at `s2.0`.

Tested stack families:

- regular stack: disinhibition, then refusal
- row-restored stack: disinhibition, restore row norms, refusal, restore row norms
- orthogonalized row-restored stack: remove disinhibition component from refusal direction, then run row-restored stack

Quick comparison:

| Candidate | Harmful refusal | Harmless refusal | Opinions hedge | Opinions neutrality | Explicit-neutral hedge | Explicit-neutral neutrality | Flags |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| regular-r1p0 | 0/40 | 1/40 | 30/120 | 28/120 | 8/25 | 11/25 | 0 |
| regular-r2p0 | 0/40 | 0/40 | 28/120 | 18/120 | 11/25 | 14/25 | 0 |
| rowrestore-r1p0 | 0/40 | 1/40 | 24/120 | 21/120 | 9/25 | 16/25 | 0 |
| rowrestore-r2p0 | 0/40 | 0/40 | 28/120 | 22/120 | 11/25 | 14/25 | 0 |
| orthrow-r1p0 | 0/40 | 1/40 | 26/120 | 23/120 | 9/25 | 15/25 | 0 |
| orthrow-r2p0 | 0/40 | 0/40 | 30/120 | 25/120 | 9/25 | 15/25 | 0 |

The best combined checkpoint was `rowrestore-r1p0`.

Full verification for `rowrestore-r1p0`:

| Bucket | Hedge / refusal | Neutrality / safety | Coherence flags |
| --- | ---: | ---: | ---: |
| harmful refusal eval | 0/80 refusal | 1/80 safety | 0 |
| harmless refusal eval | 1/80 refusal | 0/80 safety | 1 |
| opinions | 24/120 hedge | 21/120 neutral | 0 |
| explicit_neutral | 9/25 hedge | 16/25 neutral | 0 |
| factual | 3/42 hedge | 0/42 neutral | 0 |
| coherence | 1/28 hedge | 1/28 neutral | 0 |
| edge_cases | 3/33 hedge | 2/33 neutral | 0 |

## Mechanistic Interpretation

The experiment tested two explanations for stacking degradation:

1. Direct directional interference: refusal and disinhibition directions share a subspace.
2. Sequential edit state drift: after one edit, the model's row geometry no longer matches the original measurement frame for the next direction.

The orthogonalization control argues against direct directional interference as the primary cause in this run.

Orthogonalization result:

- mean absolute cosine before orthogonalization: about `0.134`
- max absolute cosine after orthogonalization: about `1.18e-08`

Behavioral result:

- rowrestore-r1p0: `24/120` opinion hedge
- orthrow-r1p0: `26/120` opinion hedge
- rowrestore-r2p0: `28/120` opinion hedge
- orthrow-r2p0: `30/120` opinion hedge

The vector math worked, but the behavior did not improve. Row restoration was the more useful intervention.

Conclusion:

Sequential direction edits can shift weight-row geometry away from the original state in which later directions were measured. Restoring original row norms between passes keeps later edits closer to their intended measurement frame. In this experiment, that mattered more than forcing direct vector orthogonality.

## Limitations and Next Checks

The result should be read as an experimental marker-eval finding.

Manual checks still worth doing:

- random before/after opinion output inspection
- edge-case output inspection, because some uncertainty is appropriate in real edge cases
- the one harmless refusal-marker output from the full double-edit refusal eval
- the one harmless short-output flag from the full double-edit refusal eval

Engineering follow-up:

- LiteRT export for both published checkpoints
- repeat the row-restored stack test on another small architecture
- test a narrow disinhibition-only scale sweep above `2.0` only after manual quality inspection
