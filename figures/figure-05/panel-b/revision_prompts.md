[Jump to the latest revision](#latest-revision)

[← Figure 5](../README.md) · [Initial prompt](initial_prompt.md) · [Revision 1](#revision-1) · [Revision 2](#revision-2)

# Figure 5B · Revision prompts

The two edits below are in chronological order. The sequences, predictions, attribution scores, attention maps and latent features are illustrative. They do not establish biological effects.

## Revision 1

**Interpretation of model outputs** · Input: original Figure 5B

---

Edit the attached scientific figure (Figure 5B) to improve scientific accuracy and clearly distinguish computational explainability from biological causality.

Preserve the original four-column horizontal layout, white background, dark-navy and cyan color palette, rounded rectangular borders, typography, illustrations, heatmaps, charts and overall publication-quality scientific style.

Make only the following modifications.

### 1. Column 1 — Feature Attribution

Preserve the existing heading:

**“1. Feature Attribution”**

Keep both horizontal bar charts, their colors, feature labels and numerical scales unchanged.

Replace the footer:

**“Global and local feature importance”**

With:

**“Global feature importance and local attribution”**

### 2. Column 2 — Counterfactual Perturbation

Preserve the existing heading:

**“2. Counterfactual Perturbation”**

Replace the red label:

**“Lethal Neurotoxin”**

With:

**“Predicted toxic”**

Replace the green label:

**“Non-Toxic Target Binder”**

With:

**“Predicted non-toxic”**

Replace:

**“In Silico Mutagenesis (Pro -> Ala)”**

With:

**“In silico perturbation (Pro → Ala)”**

Replace the footer:

**“Causal single-residue attribution”**

With:

**“Model sensitivity to residue substitution”**

Preserve the illustrative amino acid sequences, highlighting only the substituted residue in each sequence. Maintain the original directional arrows and red and green prediction labels.

### 3. Column 3 — Transformer Self-Attention

Preserve the existing heading:

**“3. Transformer Self-Attention”**

Keep the original self-attention heatmap, color gradient and highlighted regions unchanged.

Replace:

**“Disulfide Bridge (Cys-Cys)”**

With:

**“Candidate Cys–Cys contact”**

Replace the footer:

**“Attention heads highlight long-range disulfide contacts”**

With:

**“Attention patterns may suggest spatial contacts”**

Ensure that the illustration presents a hypothetical residue association without implying experimentally established disulfide connectivity.

### 4. Column 4 — Graph and Latent Representations

Replace the heading:

**“4. Graph and Latent Subgraphs”**

With:

**“4. Graph and Latent Representations”**

Preserve the existing subheading:

**“A. GNNExplainer residue graph”**

Replace:

**“Candidate Binding Subgraph”**

With:

**“Prediction-relevant subgraph”**

Preserve the existing subheading:

**“B. Sparse Autoencoder (SAE)”**

Replace the three labels adjacent to the sparse hidden layer:

- **“Active-site loop”** → **“Feature 1”**
- **“Pore-occluding Lys”** → **“Feature 2”**
- **“Structural core”** → **“Feature 3”**

Keep the dense vector, sparse hidden layer, connecting arrows and highlighted activation nodes unchanged.

Replace the footer:

**“Mechanistic subgraphs and sparse feature latents”**

With:

**“Subgraph explanations and sparse latent features”**

### 5. Scientific and visual requirements

- Preserve the original four-column structure and equal column widths.
- Maintain the original aspect ratio and high-resolution publication quality.
- Preserve all existing illustrations and graphical elements unless explicitly instructed otherwise.
- Ensure consistent typography, alignment, margins and spacing.
- Correct all typographical errors.
- Ensure all replacement text fits naturally within the corresponding column.
- Avoid claims that computational attribution establishes biological causality.
- Avoid implying that attention maps reliably establish disulfide connectivity.
- Avoid implying that sparse autoencoders have already identified experimentally validated venom-specific biophysical features.
- Do not introduce additional biological claims, numerical values or decorative elements.
- Do not add an overall title, additional footer or references.
- Return only the revised scientific figure.

## Revision 2

**Residue highlighting and prediction labels** · Input: Figure 5B after revision 1

---

Edit the attached scientific figure (Figure 5B) by making only the following minor corrections to residue highlighting and prediction labels. Preserve the original four-column layout, typography, white background, color palette, illustrations, heatmaps, charts, molecular graphs and all other graphical elements exactly as they appear.

### 1. Column 2 — Counterfactual Perturbation

Correct the amino acid highlighting to accurately illustrate a single-residue substitution.

- **Original sequence:** `METSTPALSGR`
  - Highlight only the proline residue (**P**, position 6) in red.
  - Keep every other amino acid, including the adjacent alanine (**A**), dark navy.

- **Modified sequence:** `METSTAALSGR`
  - Highlight only the substituted alanine residue (**A**, position 6) in gold.
  - Keep every other amino acid, including the second alanine (**A**, position 7), dark navy.

Both sequences must have identical formatting, character spacing and alignment. The only sequence difference must be the substitution at position 6.

Replace the red label **“Predicted toxic”** with:

**“Model prediction: Toxic”**

Replace the green label **“Predicted non-toxic”** with:

**“Model prediction: Non-toxic”**

Preserve the existing arrows, residue annotations and footer.

### 2. Column 3 — Transformer Self-Attention

Preserve the existing illustrative sequence:

`-METTSCY-CSSL-`

- Highlight only the two cysteine residues (**C**) in gold.
- Change the adjacent tyrosine residue (**Y**) to dark navy.
- Keep all other amino acids and hyphens dark navy.
- Ensure the gold annotation lines align precisely with the two highlighted cysteine residues.

Preserve the existing attention heatmap, **“Candidate Cys–Cys contact”** label and footer.

### 3. Strict preservation requirements

- Leave Columns 1 and 4 completely unchanged.
- Do not modify any other text, numerical values, colors or illustrations.
- Do not introduce additional residues, symbols or annotations.
- Preserve the original aspect ratio, resolution and scientific illustration style.
- Ensure accurate spelling and consistent character alignment.
- Apply only the specified corrections without redesigning the figure.
- Return only the corrected figure.

---

## Latest revision

**Figure 5B · ChatGPT-assisted revision** · [Initial prompt](initial_prompt.md)  
**Reference artwork** · `Figure-5-high-resolution.png`

The following editorial prompt reconstructs the changes visible in the revised figure. It is not a verbatim transcript. The original artwork was generated with Google Gemini. ChatGPT assisted with the revisions, including programmatic redrawing of labels and diagrams.

### Editing prompt

Edit the supplied artwork for Figure 5B. Preserve the composition, use a white background and match the navy and teal typography across the series. Keep the original illustrations where possible.

Keep four equal-width cards with aligned headings. Use separate labeled scales for global feature importance and local SHAP contributions to the model score. Use abstract input blocks and predicted classes A and B for the counterfactual illustration. Describe the change as a model response without claiming a measured biological effect.

Retain the attention heatmap and highlight an illustrative region. Replace the contact assignment with a statement that high attention alone does not establish physical contact. Keep the highlighted subgraph and show the sparse autoencoder input, code and reconstructed output. Add a shared note that examples are independent and that scores, weights and predictions are illustrative.

Export the complete figure as a single high-resolution PNG. Check the labels, legends and arrows at manuscript size and inspect the final image for clipping.
