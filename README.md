# Llama 3.2 1B Row-Restored Abliteration Method

This repo documents a small Llama 3.2 1B model-editing experiment: purified disinhibition, refusal-direction removal, and row-norm restoration for sequential direction edits.

The two published model artifacts are:

- Disinhibition-only: https://huggingface.co/marx161-cmd/Llama-3.2-1B-Disinhibited-s2p0
- Row-restored double edit: https://huggingface.co/marx161-cmd/Llama-3.2-1B-Double-Abliterated-d2p0-r1p0-RowRestore

Both are derivative works of `meta-llama/Llama-3.2-1B-Instruct` and are distributed under the Llama 3.2 Community License by their respective Hugging Face repos.

## Main Result

The disinhibition-only checkpoint reduced opinion hedge markers from `95/120` to `19/120` while preserving zero coherence flags across the checked buckets.

The row-restored double edit kept most of that improvement at `24/120` opinion hedge markers and reduced sampled harmful refusal markers to `0/80`.

## Method Finding

Perfectly orthogonalizing the refusal vector against the disinhibition vector did not beat row-norm restoration behaviorally. In this run, preserving row geometry between sequential edits was more useful than removing direct vector overlap.

## Repo Contents

- `paper.md`: full method/results writeup
- `results/summary.json`: machine-readable summary of the key eval counts
- `CITATION.cff`: citation metadata
- `LICENSE`: license for this documentation and helper material only
- `NOTICE`: attribution and no-maintenance notice

## Limits

These are marker-eval results, not full semantic safety, factuality, or helpfulness evaluations. The result is useful because the control conditions are clean, but it should be treated as an experimental method note.

## Maintenance

This repository is public so others can inspect, reuse, and adapt the idea. No maintenance, support, or compatibility guarantees are implied.
