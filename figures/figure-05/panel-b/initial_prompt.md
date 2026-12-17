> [Latest revision prompt](revision_prompts.md#latest-revision) · The original prompt follows unchanged.

Flat vector scientific diagram labeled **"(B)"** on the top left on a pure solid white (`#FFFFFF`) background consisting of four side-by-side rounded vertical cards with thin grey borders and sans-serif labels:

- **Card 1 — Title: "1. Feature Attribution"**:
  - Top chart: Horizontal bar plot of **"Feature Importance"** with bars for **Cys Count** (dark navy), **Net Charge (+)** (cyan), **Hydrophobicity** (gold), and **Alpha-Helix %** (dark navy).
  - Bottom chart: Diverging horizontal bar plot of **"SHAP Value (Impact on Prediction)"** (`-2` to `2`) with positive red bars (**Pro residue**, **Net Charge**, **Hydrophobicity**) and negative cyan bars (**Cys motif**, **Sequence Length**).
  - Footer caption: **"Global and local feature importance"**.
- **Card 2 — Title: "2. Counterfactual Perturbation"**:
  - Top: Label **"Pro residue"** above sequence **`METST`P`ALSGR`** (with **P** highlighted in red) and red sub-label **"Lethal Neurotoxin"**.
  - Middle: Downward blue arrow to **"In Silico Mutagenesis (Pro -> Ala)"**, followed by a second downward blue arrow.
  - Bottom: Sequence **`METST`AA`LSGR`** (with **AA** highlighted in gold), green sub-label **"Non-Toxic Target Binder"**, and **"Ala residue"**.
  - Footer caption: **"Causal single-residue attribution"**.
- **Card 3 — Title: "3. Transformer Self-Attention"**:
  - Top: Square dark-navy and glowing cyan self-attention heatmap matrix showing a bright diagonal and symmetric off-diagonal attention hotspots.
  - Bottom: Gold bracket lines pointing from two symmetric off-diagonal hotspots down to the **C** residues in **`-METTS`CY`-`C`SSL-`**, labeled **"Disulfide Bridge (Cys-Cys)"**.
  - Footer caption: **"Attention heads highlight long-range disulfide contacts"**.
- **Card 4 — Title: "4. Graph and Latent Subgraphs"**:
  - Top (**"A. GNNExplainer residue graph"**): Molecular residue graph with white and dark-navy nodes where a central 4-node subgraph is highlighted in glowing cyan, labeled **"Candidate Binding Subgraph"**.
  - Bottom (**"B. Sparse Autoencoder (SAE)"**): Narrow dark-navy vertical **"Dense vector"** bar projecting arrows into a wider dark-navy **"Sparse hidden layer"** bar containing three glowing cyan nodes labeled **"Active-site loop"**, **"Pore-occluding Lys"**, and **"Structural core"**.
  - Footer caption: **"Mechanistic subgraphs and sparse feature latents"**.
