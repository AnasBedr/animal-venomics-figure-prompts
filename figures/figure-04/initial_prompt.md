> [Latest revision prompt](revision_prompts.md#latest-revision) · The original prompt follows unchanged.

Create a publication-quality, two-panel vertical vector scientific diagram on a pure solid white (`#FFFFFF`) background with high-contrast dark navy (`#0F2537`), bright cyan (`#00A8E8`), teal-green, slate blue, and coral-red accents and crisp sans-serif typography.

**Panel (A) — Top Half:**

- Bold top-left label **"(A)"**.
- **Two side-by-side workflows separated by a vertical dashed grey divider line:**
  - **Left Side:** Top headers **"Sequence Pool"** and **"Random Split Box"**. Stacked sequences **"Paralog A: KTCYN...CCK"**, **"Paralog B: KTCYN...CCK"**, and **"Paralog C: KTCYD...CCK"** feed into a dashed light-red **"Random Split Box"** containing **"Training Set"** (top) and **"Test Set"** (bottom). A red curly bracket groups the three paralogs, pointing down to **"Potential homology leakage: Closely related sequences in both training and test sets can make performance estimates overly optimistic."** A red arrow from the split box points right to a minimalist black **"Neural Network"** icon connected down to a wide light-red rounded box reading: **"Potentially optimistic performance estimate.** May not transfer to novel toxin scaffolds or uncharacterized species."
  - **Right Side:** Top headers **"Group related sequences before splitting"** and **"Clustered Allocations"**. A grey rounded box reading **"Sequence-similarity partitioning (e.g., MMseqs2 / CD-HIT)"** branches via grey lines into three stacked colored boxes: bright teal **"Cluster 1 (Alpha-neurotoxins) [Training Split]"**, slate-blue **"Cluster 2 (Three-finger toxins) [Validation Split]"**, and green **"Cluster 3 (Novel Clade / Marine Conotoxin) [Held-out Test Split]"**. Teal arrows merge into an identical black **"Neural Network"** icon connected down to a wide light-green rounded box reading: **"More stringent generalization test** Evaluates performance on held-out sequence clusters; does not guarantee real-world performance."

**Panel (B) — Bottom Half:**

- Bold top-left label **"(B)"**.
- **Top Header Banner:** A wide rounded rectangular banner split horizontally into a dark slate-grey upper band with white bold title **"Coarse Phenotypic Label: "Neurotoxic""** and subtitle **"Monolithic category conflating fundamentally distinct biophysical mechanisms"**, and a peach-orange lower band with dark red-brown bold text **"High Risk:** Confounds ML models by forcing a shared representation across unrelated folds".
- **Transition Arrow:** A downward dark-navy arrow branches into three downward arrows interrupted at the center by the label **"Deconvolute via electrophysiology & binding assays"**.
- **Three Bottom Mechanism Cards (light-cyan rounded boxes with teal borders):**
  1. **Left Card — Title: "Nav Channel Modulators / Blockers"**:
     - Left illustration: Light-blue transmembrane Nav channel embedded in a grey lipid bilayer membrane with a cyan venom peptide bound to the outer voltage-sensing/pore region.
     - Right text: **"Pharmacological:** Pore occlusion or gating kinetics modification (inactivation delay)" and **"Canonical toxins:** Scorpion alpha-toxins, mu-conotoxins".
  2. **Center Card — Title: "Kv Channel Blockers"**:
     - Left illustration: Dark-blue transmembrane Kv channel in a lipid bilayer membrane with a bright cyan helical peptide docked over the central pore, highlighting a key side chain labeled **"Lys27"** plugging the pore entrance.
     - Right text: **"Pharmacological:** Electrostatic plugging of central ion conduction pathway" and **"Canonical toxins:** Mamba dendrotoxins, sea anemone ShK, kappa-conotoxins".
  3. **Right Card — Title: "Postsynaptic nAChR Antagonists"**:
     - Left illustration: Dark-navy pentameric nicotinic acetylcholine receptor (nAChR) embedded in a lipid bilayer membrane with a cyan three-finger toxin inserting **"Loop II"** into the extracellular binding pocket.
     - Right text: **"Pharmacological:** Competitive antagonism of acetylcholine binding pocket" and **"Canonical toxins:** Alpha-bungarotoxin, alpha-cobratoxin, alpha-conotoxins".
