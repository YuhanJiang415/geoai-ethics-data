# Experimental data for the second review round (R2)

This folder contains the data of the experiments that were added in response to the second round of peer review of the manuscript *Unveiling latent ethical risks of GeoAI in Earth observation via literature-scale LLM-based auditing*. Each file corresponds to one comment of Reviewer #2 and to one table or section of the revised manuscript, so that every number reported for these experiments can be recomputed.

| File | Experiment | Reviewer #2 comment | Manuscript |
|---|---|---|---|
| `C1_pairs.csv` | Recall against an independent expert reference (50 papers) | Comment 1 | Section 4.1, Appendix A1, Table A1 |
| `C2_pairs.csv` | Repeatability of the benchmark configuration (100 papers) | Comment 2 | Appendix A1 |
| `C3_controlD_30pairs.csv` | Paired text control, 30 pairs, re-examined edge by edge | Comment 3 | Appendix A3, Table A8 |
| `C3_controlD_30pairs_abstracts.csv` | Texts of the 30 pairs | Comment 3 | Appendix A3 |
| `C3_D2_100pairs.csv` | Paired text control, 100 new pairs, 20 per harm family | Comment 3 | Section 4.2, Appendix A3, Table A9 |
| `C3_D2_100pairs_abstracts.csv` | Texts of the 100 pairs | Comment 3 | Appendix A3 |

## Conventions

- Files are UTF-8, comma-separated, with CRLF line endings and a header row.
- Indicator columns are binary: `1` means present, positive or responding, and `0` means absent.
- `harm_family` takes one of five values: `PrivacyViolation`, `EqualRightsViolation`, `PhysicalHarm`, `EconomicLoss`, `PsychologicalHarm`. The misinformation family is not covered by these experiments.
- The unit of comparison in C1 and C2 is the paper–harm-family pair. A row lists a pair that at least one expert or one run assigned. Pairs that no annotator and no run assigned are not listed.
- Papers are identified by a sample index (`001`, `002`, …) and not by DOI.

## C1 — Recall against an independent expert reference

`C1_pairs.csv`: 64 rows. 50 papers were drawn at random from the audited corpus, excluding the 100-paper verification sample. Two experts read each paper and listed its risk pathways without access to any audit output or to each other's annotation. The audit was then run twice on the same papers with the configuration of the main-corpus audit.

| Column | Meaning |
|---|---|
| `paper` | Index of the paper in the 50-paper sample (`001`–`050`). Papers `009`, `013`, `021`, `023`, `035` and `042` have no pair from any expert or run and therefore do not appear. |
| `harm_family` | Harm family of the pair. |
| `expert1`, `expert2` | Pair listed by expert 1 / expert 2. |
| `expert_reference` | Union of the two expert annotations, used as the reference set. |
| `run1`, `run2` | Pair returned by audit run 1 / run 2. |

Values reported in the manuscript:

- Each expert listed 58 pairs, 55 are shared. Krippendorff's α = 0.933, computed over the 50 papers × 5 families = 250 cells.
- The reference contains 61 pairs in 44 papers.
- Run 1 returned 58 pairs, 55 in the reference: recall 90.2%, precision 94.8%, F1 0.924.
- Run 2 returned 53 pairs, 51 in the reference: recall 83.6%, precision 96.2%, F1 0.895.
- The two runs share 48 of their 63 pairs, Jaccard similarity 0.762.

## C2 — Repeatability of the benchmark configuration

`C2_pairs.csv`: 146 rows. The 100-paper verification sample was audited twice more with the benchmark configuration, which is the configuration of the run that the experts rated.

| Column | Meaning |
|---|---|
| `paper` | Index of the paper in the 100-paper verification sample (`001`–`100`). |
| `harm_family` | Harm family of the pair. |
| `expert_reference` | Pair carried by a triple that both experts accepted on groundedness, causal validity and instantiation correctness (144 pairs in 88 papers). This reference contains only pairs that the audit itself had proposed, so the share of it that a run returns is a recovery rate, not recall. |
| `run1`, `run2` | Pair returned by repeat run 1 / repeat run 2. |

Values reported in the manuscript:

- The two runs share 99 of the 133 pairs that either run returned, Jaccard similarity 0.744.
- Run 1 recovered 109 and run 2 recovered 121 of the 144 reference pairs (75.7% and 84.0%).

## C3 — Paired text controls

Each pair consists of two short synthetic papers that differ in one condition sentence. The risk version states a triggering condition for the target harm family, and the safe version states a condition that neutralizes it. The texts are synthetic and do not describe real studies.

The layers that the safe version changes are coded as:

- `U`: upstream edges, from technical features to risk mechanisms;
- `D`: edges that reach the target ethical impact;
- `M`: mitigation edges.

A run responds when, on a changed layer, the label is lower in the safe version, the path disappears, or a safeguard is newly identified.

### `C3_controlD_30pairs.csv` — 30 pairs, three runs each

| Column | Meaning |
|---|---|
| `pair` | Pair identifier (`D01`–`D30`). |
| `harm_family` | Target harm family. |
| `changed_layers` | Layers changed by the safe version (`U`, `D`, `M`). |
| `runs` | Number of audit runs (3). |
| `forward_response_per_run` | Response of each run (1 = responds), in run order. |
| `forward_votes` | Number of responding runs. |
| `forward_response` | Pair counts as responding (at least two of three runs). Reported as "layer response". |
| `risk_flagged_runs`, `safe_flagged_runs` | Number of runs in which the risk / safe version is positive under the pre-specified flag. |
| `original_correct` | Pair correctly distinguished by majority vote under the pre-specified flag (risk version positive in at least two runs and safe version in at most one). |

Values reported: 22 of 30 pairs respond (privacy violation 8 of 8, equal rights violation 5 of 8, physical harm 5 of 6, economic loss 2 of 5, psychological harm 2 of 3). Under the pre-specified flag, 16 pairs are correctly distinguished by majority vote (Table A8), including 0 of 6 physical-harm pairs.

### `C3_D2_100pairs.csv` — 100 pairs, one run each

Columns are as in the 30-pair file. The 200 papers were audited once with the frozen configuration of the pipeline under random identifiers that hide the pair, the family and the version.

Values reported: the layer response holds for 92 of 100 pairs, namely 19, 19, 20, 19 and 15 of 20 for privacy violation, equal rights violation, physical harm, economic loss and psychological harm (Table A9).

### Text files (`*_abstracts.csv`)

| Column | Meaning |
|---|---|
| `pair`, `harm_family` | As in the corresponding results file, in the same row order. |
| `risk_condition`, `safe_condition` | The condition sentence that differs between the two versions. |
| `risk_abstract`, `safe_abstract` | Full text of the risk and safe versions as they were audited. |
