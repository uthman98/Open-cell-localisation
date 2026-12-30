# OpenCell multimodal GNN

Predicting protein function and localisation by combining **confocal images** of endogenously tagged proteins with the **IP-MS interaction network**, using a graph neural network on the Chan Zuckerberg Biohub [OpenCell](https://opencell.czbiohub.org) dataset.

> **Status:** complete. Portfolio project 1 of 3 (see [Related projects](#related-projects)).

---

## Motivation

OpenCell measures two independent things for the same set of human proteins:

- **Where a protein is** — live-cell confocal images of each protein tagged with split-mNeonGreen at its endogenous locus, with a Hoechst nuclear counterstain.
- **What a protein binds** — an interaction network from immunoprecipitation mass spectrometry (IP-MS).

These are complementary views of the same biology: proteins that localise together often interact, and proteins that interact often localise together, but neither implies the other. A graph neural network is the natural model for this pairing: **image features become node features, and the interactome becomes the graph**, so each protein is represented by its own appearance *and* by the company it keeps.

**Question.** Does combining image appearance with interaction context predict a protein's localisation and functional group better than either modality alone?

---

## Data

| Source | Content |
|---|---|
| OpenCell images | Confocal fields per tagged protein: mNeonGreen (protein) and Hoechst (nuclei) channels |
| OpenCell IP-MS interactome | Protein–protein interactions with interaction scores, used as graph edges |
| OpenCell annotations | Manually curated subcellular localisation categories per protein, used as labels |

| Scale | |
|---|---|
| Proteins with localisation annotations | 1,310 |
| Proteins with image embeddings | 1,311 (from 5,242 fields of view) |
| Interactions after cleaning | 25,614, from 1,133 baits |
| Distinct proteins in the network | 4,784 |

Annotations come at three confidence grades (3 = prominent, 2 = clear but minor, 1 = weak). Grades 3 and 2 are treated as positive labels; compartments with fewer than 20 proteins are dropped. Most proteins are annotated to more than one compartment, making this a **multi-label** problem.

**Important caveat carried through the project:** the localisation labels were annotated **from the images**. Predicting labels from image features is therefore partly circular, and image-based performance is best read as an upper bound on what is recoverable, rather than as an independent prediction. The interactome is the genuinely independent modality.

---

## Methods

### 1. Image features
Four fields of view per protein, each a 2D maximum projection. The tagged-protein channel is rescaled per image, split into a 2x2 grid of tiles, resized to 224 px and passed through a frozen **DINOv2 ViT-S/14**. Each tile is represented by its CLS token concatenated with the mean of its patch tokens (768 values); tiles and fields of view are averaged to one vector per protein.

Keeping the backbone frozen means the evaluation asks what the pretrained representation already contains, and keeps the image encoder from ever seeing a label.

### 2. The interaction graph
IP-MS interactions become undirected edges between protein nodes, weighted by log interaction stoichiometry and standardised. Nodes include every bait, every interactor and every annotated or imaged protein, so the graph carries proteins that have no image of their own but connect two that do. Node features are the image embedding, a flag marking whether an image exists, and log degree.

### 3. Visualisation before modelling
Before any model is fitted, the notebook inspects the data: image galleries per localisation class, a t-SNE of the DINOv2 embeddings coloured by annotation, and network plots of the interactome and its communities. This is deliberate — it shows which classes are visually distinct before a model claims to separate them.

### 4. The GNN
A graph neural network propagates information between interacting proteins, so each protein's representation combines its own image features with those of its partners. Compared against:

- **Image features alone** (an MLP on DINOv2 embeddings, no graph)
- **Graph alone** (node structure without image features)

Four models are compared on identical splits:

| Model | What it uses |
|---|---|
| MLP | image embeddings only, no graph |
| Label propagation | graph only, no image |
| GraphSAGE | image + graph, mean aggregation |
| GATv2 | image + graph, attention-weighted aggregation |

Training uses multi-label binary cross-entropy with early stopping on validation average precision.

**The decisive test: hide the protein's own image.** Because the labels were annotated from the images, a model that sees a protein's own image is partly reading the answer. Re-running evaluation with each test protein's image features zeroed asks the real question: can the network alone place a protein, from the images of its partners? This is guilt by association, measured.

### 5. Evaluation
Proteins that are both annotated and imaged form the evaluation pool, split 60/20/20 into train, validation and test, repeated over 5 random splits with results averaged. Average precision is the headline metric, reported overall and per compartment, since class sizes are very unbalanced.

**Known limitation of this split.** Proteins are assigned at random, so paralogues and family members can land on both sides. For a graph model whose signal is the interactome this matters less than it would for a sequence model, but it is not nothing. Project 3 addresses it directly with homology-aware folds on the same proteins.

---

## Results

<!-- FILL: run the model-comparison cells and paste the summary table here.

| Model | Inputs | Average precision | AP with own image hidden |
|---|---|---|---|
| MLP | image only | | |
| Label propagation | graph only | | n/a |
| GraphSAGE | image + graph | | |
| GATv2 | image + graph | | |

Also worth stating: which compartments the graph helps most (from the per-class comparison),
and an example or two from the test-set prediction table.
-->

**Qualitative observations**

- The t-SNE of DINOv2 embeddings separates the major localisation classes, showing that a model pretrained on natural photographs captures biologically meaningful structure in fluorescence micrographs without any adaptation.
- Interacting proteins share compartments far more often than chance, which is the premise the GNN rests on and is checked explicitly before any model is trained.
- Ego networks around individual baits, such as CAPZB, show interactors drawn from a small number of compartments rather than scattered across all of them.

---

## Repository structure

```
opencell-gnn/
├── opencell_gnn.ipynb      # the complete analysis, top to bottom
├── README.md
└── outputs/                # saved embeddings, figures and result tables
```

The whole analysis lives in one notebook, by design: downloading, visualising, modelling and evaluating in a single readable sequence.

## Running it

Built for Google Colab. A T4 GPU makes the DINOv2 feature extraction about 10x faster; everything else runs on CPU.

Run the notebook top to bottom. Tables download from `opencell.czbiohub.org`, with the bioRxiv supplementary sheets as a fallback; images download from the public S3 bucket (about 3.7 GB at the default of 4 fields of view per protein). `MAX_TARGETS` can be set to a small number for a quick pass. Point `DATA_DIR` at a Google Drive folder to keep the downloads and the cached DINOv2 features between sessions.

Key settings at the top of the notebook: `FOVS_PER_TARGET`, `LABEL_GRADES`, `MIN_CLASS_SIZE`, `N_REPEATS`, `SEED`.

---

## Limitations

- **Label circularity.** Localisation annotations derive from the images, so image-based scores are not independent predictions.
- **IP-MS coverage is incomplete and asymmetric.** Only 1,133 proteins were used as baits, so the network is denser around them; absence of an edge is not evidence of absence of an interaction.
- **Random splits do not control for homology.** See the note under Evaluation.
- **One cell line (HEK293T).** Localisation can differ between cell types.
- **Tagging can perturb.** Endogenous split-mNeonGreen tagging is gentle, but a tag can still affect a protein's behaviour.

## Related projects

1. **OpenCell multimodal GNN** (this repository) — images + interactome
2. **[Xenium breast cancer TME](../xenium-breast-tme)** — H&E histology + spatial transcriptomics
3. **OpenCell localisation from sequence and structure** — protein language model + AlphaFold vs the interactome

## References

- Cho NH, et al. OpenCell: endogenous tagging for the cartography of human cellular organization. *Science*, 2022.
- Oquab M, et al. DINOv2: learning robust visual features without supervision. 2023.
- Hamilton W, Ying R, Leskovec J. Inductive representation learning on large graphs. NeurIPS, 2017.
