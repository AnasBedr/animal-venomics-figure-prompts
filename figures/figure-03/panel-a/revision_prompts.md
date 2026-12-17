[Jump to the latest revision](#latest-revision)

[← Figure 3](../README.md) · [Initial prompt](initial_prompt.md) · [Revision 1](#revision-1) · [Revision 2](#revision-2)

# Figure 3A · Revision prompts

The first edit replaced the original taxon estimates with three published snapshots. The second aligned the animal colors with the chart legend and shortened the takeaway. The prompts below record the requested edits. No figure files are included.

**Data provenance.** [Kirchhoff et al. (2026), *Database*, baag032](https://doi.org/10.1093/database/baag032) report the total entry counts in Table 1 and the combined shares of the four orders in the Results section accompanying Figure 2. The remaining shares are calculated as 100% minus each published share. The unit is a venom tissue–annotated protein entry.

## Revision 1

**Taxonomic representation over time** · Input: original Figure 3A

---

Edit the attached scientific figure (Figure 3A) to improve its quantitative accuracy and scientific rigor while preserving its original publication-quality visual style, pure white background (#FFFFFF), dark navy and cyan color palette, typography, rounded borders, animal silhouettes and overall horizontal layout.

The revised figure should illustrate the evolution of taxonomic representation in venom tissue–annotated Tox-Prot entries between 2005 and 2025, based on the published findings of Kirchhoff et al. (2026).

Make only the following modifications.

### 1. Left panel — Temporal changes in taxonomic representation

Replace the existing seven horizontal bars with three horizontal 100% stacked bars illustrating changes in taxonomic representation across three Tox-Prot releases.

Add the following heading above the chart:

**“Taxonomic representation in Tox-Prot (2005–2025)”**

Use the following verified numerical values from Kirchhoff et al. (2026), with the remaining-order percentages calculated as complements of the published values.

| Year | Total entries | Four dominant orders | All remaining orders |
|---|---:|---:|---:|
| 2005 | 1,379 | 95.50% | 4.50% |
| 2015 | 6,012 | 94.63% | 5.37% |
| 2025 | 7,418 | 89.77% | 10.23% |

Display the three bars vertically in chronological order, with the following labels on the left:

- **2005 (n = 1,379)**
- **2015 (n = 6,012)**
- **2025 (n = 7,418)**

Each horizontal stacked bar must represent exactly 100%, with identical total bar lengths and mathematically proportional segments.

Use the following colors:

- **Dark navy (#0F2537):** Four dominant orders.
- **Bright cyan (#00A8E8):** All remaining orders.

Display the dominant-order percentages in bold white text inside the dark-navy segments. Position the smaller percentages immediately outside the cyan segments using thin leader lines where necessary to maintain readability.

Add a clean, compact legend beneath the chart:

- **Four dominant orders:** Squamata, Araneae, Neogastropoda and Scorpiones.
- **All remaining orders.**

Label the horizontal axis:

**“Percentage of venom tissue–annotated Tox-Prot entries (%)”**

Use axis ticks at 0%, 20%, 40%, 60%, 80% and 100%.

### 2. Right panel — Taxonomic imbalance in 2025

Preserve the existing dark-navy tilted balance scale, its overall proportions and minimalist scientific illustration style.

Add a centered heading above the balance scale:

**“Tox-Prot, 2025”**

On the lower left pan, include four recognizable animal silhouettes representing:

- A snake (Squamata).
- A spider (Araneae).
- A cone snail (Neogastropoda).
- A scorpion (Scorpiones).

Use alternating dark-navy and bright-cyan silhouettes.

Replace the corresponding heading with:

**“Four dominant orders”**  
**“89.77% of entries”**

On the elevated right pan, include smaller muted slate-blue silhouettes representing a centipede, bee and other less represented venomous animals.

Remove the jellyfish silhouette because Cnidaria were excluded from the principal venom-tissue-filtered dataset.

Replace the corresponding heading with:

**“All remaining orders”**  
**“10.23% of entries”**

Ensure that the balance scale communicates the unequal representation of database entries without implying differences in natural species diversity, biological importance or toxicity.

### 3. Bottom takeaway banner

Preserve the existing light-blue rounded rectangular banner and replace its entire text with:

**“Key takeaway:** Despite increasing taxonomic diversity, four orders accounted for nearly 90% of venom tissue–annotated Tox-Prot entries in 2025. This imbalance may limit model generalization to underrepresented taxa.”

Keep “Key takeaway” in bold dark navy, followed by regular-weight dark text.

### 4. Source attribution

Add a discreet, legible, dark-grey source attribution beneath the chart:

*“Data source: Kirchhoff et al. (2026), Database, baag032. DOI: 10.1093/database/baag032.”*

### 5. Scientific and visual requirements

- Preserve the original flat-vector scientific illustration style.
- Maintain the original aspect ratio and high-resolution publication quality.
- Use consistent, professional sans-serif typography throughout.
- Reproduce all six percentages and three entry counts exactly as supplied.
- Preserve two decimal places for every percentage within the chart and balance scale.
- Ensure that each stacked bar totals exactly 100%.
- Ensure that all three bars have identical overall lengths.
- Do not confuse protein entry counts with species counts.
- Do not introduce additional statistics, biological claims or decorative elements.
- Do not retain the original individual taxonomic percentages.
- Do not include Cnidaria or jellyfish.
- Do not introduce unsupported causal claims about machine learning performance.
- Avoid overlapping labels, distorted animal silhouettes, spelling errors and unnecessary visual clutter.
- Produce a clean, balanced scientific figure suitable for publication in a high-impact review journal.
- Return only the revised figure, without explanatory text outside the illustration.

## Revision 2

**Color consistency and layout** · Input: Figure 3A after revision 1

---

Edit the attached scientific figure by making only the following minor visual corrections. Preserve the existing layout, typography, numerical data, proportions, chart, animal silhouettes, balance scale and overall scientific illustration style.

**1. Correct the animal silhouette colors in the right panel.**

- Change the snake and cone snail silhouettes from cyan to dark navy (#0F2537).
- Keep the spider and scorpion silhouettes dark navy (#0F2537).
- Change the bee, centipede and ant silhouettes from slate grey to bright cyan (#00A8E8).
- Ensure that all four animals on the lower left pan share the same dark-navy color as the dominant-order segments in the stacked bar chart.
- Ensure that all animals on the elevated right pan share the same bright-cyan color as the remaining-order segments in the stacked bar chart.
- Preserve the dark-navy balance scale.

**2. Correct the bottom banner alignment.**

Place the light-blue takeaway banner entirely within the outer rounded border, maintaining consistent margins and preventing overlapping borders.

**3. Simplify the takeaway text.**

Replace the existing text with:

**“Key takeaway:** Four taxonomic orders accounted for nearly 90% of venom tissue–annotated Tox-Prot entries in 2025. This imbalance may limit model generalization to underrepresented taxa.”

**4. Preserve scientific accuracy.**

Do not change any numerical values, percentages, entry counts, axis labels, taxonomic names, source attribution or DOI. Preserve all other elements exactly as they appear in the original image. Do not redesign the figure.

---

## Latest revision

**Figure 3A · ChatGPT-assisted revision** · [Initial prompt](initial_prompt.md)  
**Reference artwork** · `Figure-3-high-resolution.png`

The following editorial prompt reconstructs the changes visible in the revised figure. It is not a verbatim transcript. The original artwork was generated with Google Gemini. ChatGPT assisted with the revisions, including programmatic redrawing of labels and diagrams.

### Editing prompt

Edit the supplied artwork for Figure 3A. Preserve the composition, use a white background and match the navy and teal typography across the series. Keep the original illustrations where possible.

Preserve the horizontal stacked bars and 2025 balance scale. Redraw the bars on a shared 0–100% axis. Use navy for Squamata, Araneae, Neogastropoda and Scorpiones combined, and cyan for all remaining orders. Keep the share for the smaller segment just outside each bar.

| Release | Entries | Four orders | Remaining orders |
| --- | ---: | ---: | ---: |
| 2005 | 1,379 | 95.50% | 4.50% |
| 2015 | 6,012 | 94.63% | 5.37% |
| 2025 | 7,418 | 89.77% | 10.23% |

Use the entry counts and combined shares from [Kirchhoff et al. (2026)](https://doi.org/10.1093/database/baag032). Calculate each remaining share as 100% minus the published share. Label the denominator as entries with venom tissue annotations. Retain the citation below the takeaway. Describe the potential implications of imbalance cautiously.

Export the complete figure as a single high-resolution PNG. Check the labels, legends and arrows at manuscript size and inspect the final image for clipping.
