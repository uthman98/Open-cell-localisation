# What predicts where a protein goes? Sequence, structure and interactions under homology control

A controlled comparison of three data modalities for predicting human protein subcellular
localisation, evaluated under four nested levels of train/test relatedness control.

**Headline result.** How strictly an evaluation controls for relatedness does not just change
the scores — it changes which modality looks best. A protein language model loses 0.130 macro
average precision between a random split and a sequence-plus-structure split; a 32-dimensional
summary of a protein's interaction partners loses 0.047. A gap of 0.102 between them narrows
to 0.019.

Full write-up: https://claude.ai/artifact/DgbyMk9yiAP5GEkFT7jwGs

---

## The question

A protein reaches its compartment by carrying information the sorting machinery can read.
Some of that information is an explicit address written in the sequence — a cleavable signal
peptide, a nuclear localisation signal, a transmembrane segment. Some is implicit in the fold.
And some is not in the protein at all, but in its company: a subunit of the nucleolar processing
machinery is nucleolar because of what it binds.

Those three sources map onto three measurable modalities. This project holds the classifier, the
labels and the proteins fixed, and varies only two things — which modality the probe sees, and
how strictly relatedness between training and test proteins is controlled.

Four questions:

1. How well does sequence alone predict compartment, and does a larger language model help?
2. Does coarse structural information add anything on top of a sequence representation?
3. Does the interaction neighbourhood add anything, and for which compartments?
4. How much of each modality's apparent performance survives relatedness control?

---

## Findings

**1 · Sequence predicts compartment, and scale matters.** ESM-2 650M reaches 0.425 macro AP on
homology-controlled folds against a chance level of 0.120 and a composition baseline of 0.244.
Going from 35M to 650M parameters adds 0.098 — more than the composition baseline's entire margin
over chance.

**2 · Coarse structure is redundant with the language model.** Eleven AlphaFold-derived descriptors
reach 0.189 on their own, but concatenating them onto ESM-2 changes macro AP by −0.001, +0.001,
0.000 and +0.002 across the four controls. Four independent evaluation regimes, same answer.
These descriptors appear to be recoverable from sequence.

**3 · The interaction neighbourhood is the complementary modality.** Thirty-two network features
reach 0.374 alone — within 0.051 of a 1,280-dimensional language model — and add 0.047 on top of
it. The gain holds under every control and *widens* as control tightens (+0.041, +0.047, +0.041,
+0.058).

**4 · Leakage sensitivity scales with how much a representation encodes identity.** The drop from
random to the loosest structural control is 0.008 for structural descriptors, 0.011 for
composition, 0.047 for the interactome and 0.130 for ESM-2. The ordering tracks how precisely each
representation can identify an individual protein.

---

## Data

| Source | What it provides |
| --- | --- |
| [OpenCell](https://opencell.czbiohub.org/) | Expert-graded immunofluorescence localisation annotations and IP-MS interactions, from 1,311 CRISPR-tagged HEK293T lines |
| [UniProt](https://www.uniprot.org/) + [MyGene.info](https://mygene.info/) | Canonical sequences and Ensembl → UniProt mapping |
| [AlphaFold DB](https://alphafold.ebi.ac.uk/) | Predicted structures (API version probed at runtime; currently v6) |

**Cohort construction.** 1,310 annotated proteins → 1,308 mapped to a reviewed UniProt entry
(FAM174C and ORAI1 did not map) → 1,306 after deduplicating two Ensembl genes sharing an accession
→ **1,294 proteins** after dropping 12 annotated only to below-threshold compartments.

**Labels.** Compartments with ≥ 20 proteins were kept, giving **15 classes**. Mitochondria (13) and
focal adhesions (11) fell below the threshold. The task is multi-label: 516 proteins carry one
compartment, 583 carry two, 211 carry three or more.

| Compartment | n | | Compartment | n |
| --- | --- | --- | --- | --- |
| cytoplasmic | 592 | | centrosome | 62 |
| nucleoplasm | 483 | | big_aggregates | 50 |
| vesicles | 298 | | cell_contact | 46 |
| membrane | 152 | | cytoskeleton | 46 |
| nuclear_punctae | 120 | | nuclear_membrane | 36 |
| er | 118 | | nucleolus_fc_dfc | 28 |
| chromatin | 115 | | | |
| golgi | 89 | | | |
| nucleolus_gc | 87 | | | |

Macro chance for this class mix is **0.120**.

---

## Representations

| Modality | Dim | How it is built |
| --- | --- | --- |
| Composition | 20 | Fraction of each amino acid in the canonical sequence |
| Composition + length | 21 | As above, plus log sequence length |
| Structure | 11 | Helix/sheet fraction, radius of gyration, mean and low pLDDT, surface charge and hydrophobicity summaries |
| ESM-2 35M | 480 | Mean-pooled final layer, CLS/EOS excluded |
| ESM-2 650M | 1,280 | As above from `facebook/esm2_t33_650M_UR50D`; sequences > 1,022 residues split into overlapping windows and averaged (1,306 proteins → 1,620 windows) |
| Interactome | 32 | Label frequencies among 1-hop and 2-hop IP-MS partners, plus degree terms |

AlphaFold models retrieved for **1,284 / 1,294 (99.2%)**; the remaining 10 median-imputed.
Secondary structure assigned geometrically from Cα spacing, giving 0.38 helix and 0.16 sheet.
Interaction graph: **4,906 nodes, 25,897 undirected edges**; 1,229 of 1,294 modelling proteins
connected, median degree 9.

> **Interactome features are rebuilt per fold from training labels only.** Test-fold labels never
> enter feature construction. This is the step that makes it a prediction rather than a lookup.

---

## Evaluation design

Four nested controls. Groups are formed as **connected components** so no two related proteins can
land in different folds, then five folds are drawn with `StratifiedGroupKFold`, stratified on each
protein's **rarest** compartment so small classes spread across folds.

| Control | Grouping | Removes |
| --- | --- | --- |
| `fold_random` | none | nothing |
| `fold` (sequence 40%) | CD-HIT clusters at 40% identity | recognisable homologues |
| `fold_struct_strict` | sequence clusters ∪ Foldseek neighbours, strict threshold | close structural analogues |
| `fold_struct_loose` | as above, permissive threshold | fold-level analogues |

Verification: `clusters split across folds: 0`.

**Probes.** One-vs-rest L2 logistic regression on standardised features, `class_weight="balanced"`.
Identical for every modality, so row differences reflect the representation and not the classifier.

**Metric.** Macro average precision. Chosen over AUC because classes are small and imbalanced and
because the chance level of AP is the class prevalence, which makes each per-class number
interpretable on its own. Per-class scores use **pooled out-of-fold predictions** (the rarest class
has as few as 3 members in a fold); headline macro figures are fold means.

---

## Results

### Aim 1 — sequence

| Features | Sequence 40% | Random |
| --- | --- | --- |
| Composition (20) | 0.244 ± 0.015 | 0.250 ± 0.011 |
| Composition + length (21) | 0.250 ± 0.011 | 0.255 ± 0.013 |
| ESM-2 35M (480) | 0.327 ± 0.033 | 0.403 ± 0.024 |
| ESM-2 650M (1,280) | 0.425 ± 0.039 | 0.496 ± 0.026 |

Mean ± SD over five folds. Chance 0.120.

Per-compartment, pooled out-of-fold on the sequence 40% control:

| Compartment | n | chance | composition | ESM-2 650M |
| --- | --- | --- | --- | --- |
| cytoplasmic | 592 | 0.457 | 0.527 | 0.750 |
| nucleoplasm | 483 | 0.373 | 0.537 | 0.653 |
| nucleolus_gc | 87 | 0.067 | 0.323 | 0.631 |
| vesicles | 298 | 0.230 | 0.459 | 0.593 |
| er | 118 | 0.091 | 0.357 | 0.565 |
| chromatin | 115 | 0.089 | 0.271 | 0.466 |
| membrane | 152 | 0.117 | 0.149 | 0.404 |
| centrosome | 62 | 0.048 | 0.081 | 0.393 |
| golgi | 89 | 0.069 | 0.140 | 0.365 |
| nuclear_punctae | 120 | 0.093 | 0.180 | 0.348 |
| cytoskeleton | 46 | 0.036 | 0.087 | 0.289 |
| nuclear_membrane | 36 | 0.028 | 0.058 | 0.260 |
| nucleolus_fc_dfc | 28 | 0.022 | 0.095 | 0.137 |
| cell_contact | 46 | 0.036 | 0.064 | 0.108 |
| big_aggregates | 50 | 0.039 | 0.043 | 0.085 |

The ranking is not driven by class size — the ER (118) scores 0.565 while nuclear punctae (120)
scores 0.348. What separates the top is an explicit, sequence-encoded address. The bottom is
equally interpretable: `big_aggregates` is an overexpression phenotype rather than a destination,
and `cell_contact` and `nucleolus_fc_dfc` are defined by assembly with partners.

### Aim 2 — structure

| Control | ESM-2 650M | + structure | Δ |
| --- | --- | --- | --- |
| random | 0.496 | 0.495 | −0.001 |
| sequence 40% | 0.425 | 0.426 | +0.001 |
| + structure (strict) | 0.393 | 0.393 | 0.000 |
| + structure (loose) | 0.366 | 0.368 | +0.002 |

Structure alone: 0.192 / 0.189 / 0.184 / 0.184 across the same four controls.

This is a statement about *these descriptors*, not about structure. Eleven whole-protein averages
discard position, which is the dimension along which most sorting signals are defined.

### Aim 3 — interactome

| Compartment | chance | interactome | ESM-2 | combined | gain |
| --- | --- | --- | --- | --- | --- |
| nucleolus_fc_dfc | 0.022 | **0.326** | 0.137 | 0.305 | +0.168 |
| cytoskeleton | 0.036 | **0.305** | 0.289 | 0.399 | +0.110 |
| er | 0.091 | 0.479 | 0.565 | 0.674 | +0.109 |
| nuclear_punctae | 0.093 | **0.415** | 0.348 | 0.404 | +0.056 |
| nucleoplasm | 0.373 | 0.652 | 0.653 | 0.710 | +0.056 |
| golgi | 0.069 | 0.248 | 0.365 | 0.399 | +0.033 |
| vesicles | 0.230 | 0.537 | 0.593 | 0.626 | +0.033 |
| nucleolus_gc | 0.067 | 0.397 | 0.631 | 0.659 | +0.028 |
| nuclear_membrane | 0.028 | 0.160 | 0.260 | 0.288 | +0.028 |
| cell_contact | 0.036 | 0.072 | 0.108 | 0.127 | +0.020 |
| cytoplasmic | 0.457 | 0.655 | 0.750 | 0.767 | +0.017 |
| membrane | 0.117 | 0.318 | 0.404 | 0.418 | +0.015 |
| chromatin | 0.089 | 0.435 | 0.466 | 0.478 | +0.012 |
| big_aggregates | 0.039 | 0.058 | 0.085 | 0.082 | −0.003 |
| centrosome | 0.048 | 0.148 | 0.393 | 0.335 | −0.058 |

Bold marks the three compartments where the network alone beats the language model. They share a
property: membership is conferred by **assembly into a body or filament**, not by an address the
protein carries. This is close to complementary with the sequence ranking — the network helps most
exactly where sequence does worst.

The centrosome is the one substantial loss. Centrosomal scaffolds are large, insoluble and poorly
recovered by immunoprecipitation, so the network's picture of that compartment is sparse and
misleading. `cell_contact`'s small gain is best read the same way — an assay limitation rather than
evidence against the hypothesis.

### Aim 4 — the strictness gradient

| Features | random | sequence 40% | + struct (strict) | + struct (loose) | drop |
| --- | --- | --- | --- | --- | --- |
| structure (11) | 0.192 | 0.189 | 0.184 | 0.184 | 0.008 |
| composition (20) | 0.250 | 0.244 | 0.245 | 0.239 | 0.011 |
| interactome (32) | 0.394 | 0.374 | 0.367 | 0.347 | 0.047 |
| ESM-2 650M (1,280) | 0.496 | 0.425 | 0.393 | 0.366 | **0.130** |
| ESM-2 650M + structure | 0.495 | 0.426 | 0.393 | 0.368 | 0.127 |
| ESM-2 650M + interactome | **0.537** | 0.472 | 0.434 | 0.424 | 0.113 |

The gap between ESM-2 and the interactome roughly halves at each step: **0.102 → 0.051 → 0.026 →
0.019**. A reader given only the random column would conclude the language model vastly outperforms
32 network features. Under the strictest control they are close to equivalent.

Worth noting separately: sequence-identity clustering at 40% is the field's usual standard, yet
adding structural grouping costs ESM-2 a *further* 0.059 on top of the 0.071 that identity
clustering cost it. Structural analogy below the identity threshold is not a hypothetical leak.

---

## Repository layout

```
opencell_localisation.ipynb        # the whole pipeline, resumable at each stage

ensg_to_uniprot.csv                # identifier mapping
proteins.csv                       # accession, gene, sequence, length
labels.csv / labels_dedup.csv      # 1,294 × 15 multi-label matrix
folds.csv / folds_all.csv          # the four fold assignments
interactions.csv                   # IP-MS edge list
structure_features.csv             # 11 descriptors per protein

seq/opencell_proteins.fasta        # canonical sequences
seq/dedup.fasta, seq/cdhit_*       # CD-HIT clustering at 40%
emb/esm2_650M.npz                  # 1,306 × 1,280
emb/esm2_35M.npz                   # 1,306 × 480
struct/*.pdb                       # 1,284 AlphaFold models
struct/plddt_per_residue.npz

results/all_probes.csv             # per-fold macro AP, every (split, features) pair
results/per_class_AP.csv
results/strictness_figure.png
```

Every number in this README is computed from `results/all_probes.csv` and the two per-class tables.

## Running it

```bash
pip install -U transformers biopython
apt-get install -y cd-hit
# foldseek binary from https://github.com/steineggerlab/foldseek
```

A GPU is needed for the 650M embeddings (~20 min for 1,620 windows); everything downstream runs on
CPU in minutes. Intermediates are written to disk at each stage, so the notebook can be resumed
from any point without recomputing embeddings or re-downloading structures.

---

## Two bugs worth recording

Both produced results that looked entirely valid before they were caught. Both are the reason the
pipeline now asserts on the *distribution* of a derived feature rather than only on the absence of
an exception.

**Silent AlphaFold loss.** Downloading with eight parallel workers triggered HTTP 429 rate
limiting. 1,194 of 1,294 structures were lost, and `fillna(median)` then produced a
complete-looking feature table in which almost every row was the same imputed vector. Fixed with
three workers, `Retry-After` handling and exponential backoff, plus an explicit coverage assertion
(now 99.2%).

**Secondary structure recorded as 100% coil.** `annotate_sse` returned integer codes, not the
`'a'`/`'b'`/`'c'` characters the feature function compared against, so every comparison failed
silently and every protein was recorded as entirely coil. Fixed by calibrating helix and sheet
geometrically from Cα(i, i+3) and Cα(i, i+4) distances rather than trusting the library's return
values — now 0.38 helix, 0.16 sheet, which matches expectation for a human proteome sample.

---

## Limitations

- **Mitochondria are absent** (13 proteins, below threshold). This is the most consequential gap:
  transit peptides are among the best-characterised sorting signals, so the apparent ceiling for
  the sequence modality is probably understated.
- **One cell line.** OpenCell annotations come from HEK293T. Conditionally localised proteins are
  represented by one of their addresses.
- **Linear probes only.** Deliberate — it isolates what the representation carries from what a
  classifier can extract — but it makes the absolute scores lower bounds.
- **Structure is coarse.** Eleven whole-protein averages discard position entirely.
- **The interactome is one assay.** IP-MS under-recovers insoluble scaffolds and membrane
  complexes, visible in the centrosome and cell-contact results.
- **Foldseek thresholds are not externally calibrated.** The ordering of the four controls is
  robust; the exact size of the strict → loose step is not.
- **Scale.** 1,294 proteins, rarest class 28. Pooled out-of-fold scoring mitigates this but does
  not remove it.

## Next steps

1. **Per-residue attribution** against UniProt-annotated signal peptides and NLSs, to test the
   mechanistic reading of the compartment-level pattern directly.
2. **An image oracle** from the paired OpenCell immunofluorescence images, giving an upper bound on
   what is recoverable about localisation.
3. **Position-aware structural features** — per-residue pLDDT profiles, surface patches, or a graph
   over the folded structure — to test whether the redundancy result survives.
4. **Restoring mitochondria** by pooling OpenCell with an orthogonal annotation source.

---

## References

1. Cho NH, Cheveralls KC, Brunner A-D, Kim K, Michaelis AC, et al. OpenCell: endogenous tagging for
   the cartography of human cellular organization. *Science* 375(6585):eabi6983, 2022.
   [10.1126/science.abi6983](https://doi.org/10.1126/science.abi6983)
2. Lin Z, Akin H, Rao R, Hie B, Zhu Z, et al. Evolutionary-scale prediction of atomic-level protein
   structure with a language model. *Science* 379(6637):1123–1130, 2023.
   [10.1126/science.ade2574](https://doi.org/10.1126/science.ade2574)
3. van Kempen M, Kim SS, Tumescheit C, Mirdita M, Lee J, Gilchrist CLM, Söding J, Steinegger M.
   Fast and accurate protein structure search with Foldseek. *Nature Biotechnology*
   42(2):243–246, 2024.
   [10.1038/s41587-023-01773-0](https://doi.org/10.1038/s41587-023-01773-0)
4. Thumuluri V, Almagro Armenteros JJ, Johansen AR, Nielsen H, Winther O. DeepLoc 2.0: multi-label
   subcellular localization prediction using protein language models. *Nucleic Acids Research*
   50(W1):W228–W234, 2022.
   [10.1093/nar/gkac278](https://doi.org/10.1093/nar/gkac278)
5. DeepLoc 2.1: multi-label membrane protein type prediction using protein language models.
   *Nucleic Acids Research* 52(W1), 2024.
   [10.1093/nar/gkae237](https://doi.org/10.1093/nar/gkae237)
6. Kapoor S, Narayanan A. Leakage and the reproducibility crisis in machine-learning-based science.
   *Patterns* 4(9):100804, 2023.
   [10.1016/j.patter.2023.100804](https://doi.org/10.1016/j.patter.2023.100804)
7. Kabir A, et al. Advancing protein language model performance with homology-aware evaluation.
   *Bioinformatics Advances* 4(1):vbae119, 2024.
   [10.1093/bioadv/vbae119](https://doi.org/10.1093/bioadv/vbae119)

References 1–4 and 6 were verified against the publisher record. For 5 and 7, the DOI and title
were verified but the full author list was not.
