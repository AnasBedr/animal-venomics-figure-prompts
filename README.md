![Animal Venomics — Figure prompts and provenance](assets/header.svg)

<h1 align="center">Artificial intelligence in animal venom research</h1>
<p align="center"><em>Advances, challenges and future directions</em></p>

<p align="center">
  <a href="#figure-index"><img src="assets/nav/figures.svg" alt="Figure index" height="40"></a>
  <a href="#revision-notes"><img src="assets/nav/history.svg" alt="Revisions" height="40"></a>
  <a href="#image-generation"><img src="assets/nav/source.svg" alt="Provenance" height="40"></a>
  <a href="https://github.com/AnasBedr/animal-venomics-figure-prompts/archive/refs/heads/main.zip"><img src="assets/nav/download.svg" alt="Download ZIP" height="40"></a>
</p>

<p align="center"><strong>11</strong> initial prompts &nbsp; · &nbsp; <strong>7</strong> revisions &nbsp; · &nbsp; <strong>5</strong> figures &nbsp; · &nbsp; <strong>1</strong> graphical abstract</p>

## Figure index

Select a figure to read its original record or a panel letter to open its prompt. Figures 2 and 4 each use one prompt for both panels. The [graphical abstract revision](figures/graphical-abstract/revision_prompts.md) includes the updated design prompt and attribution. The repository ZIP contains the archived records and prompts. Manuscript artwork is excluded.

| Figure | Topic | Initial | Revisions |
| :--- | :--- | :--- | :--- |
| [Graphical abstract](figures/graphical-abstract/README.md) | Artificial intelligence in animal venom research | [Prompt](figures/graphical-abstract/initial_prompt.md) | [Redesign (1)](figures/graphical-abstract/revision_prompts.md) |
| [Figure 1](figures/figure-01/README.md) | Peptide sequences and structural representations | [A](figures/figure-01/panel-a/initial_prompt.md) · [B](figures/figure-01/panel-b/initial_prompt.md) · [C](figures/figure-01/panel-c/initial_prompt.md) | — |
| [Figure 2](figures/figure-02/README.md) | Geometric graphs and multimodal representations | [A and B](figures/figure-02/initial_prompt.md) | — |
| [Figure 3](figures/figure-03/README.md) | Taxonomic coverage and negative controls | [A](figures/figure-03/panel-a/initial_prompt.md) · [B](figures/figure-03/panel-b/initial_prompt.md) | [A (2)](figures/figure-03/panel-a/revision_prompts.md) · [B (1)](figures/figure-03/panel-b/revision_prompts.md) |
| [Figure 4](figures/figure-04/README.md) | Sequence partitioning and functional annotation | [A and B](figures/figure-04/initial_prompt.md) | — |
| [Figure 5](figures/figure-05/README.md) | Explainability and proposed applications | [A](figures/figure-05/panel-a/initial_prompt.md) · [B](figures/figure-05/panel-b/initial_prompt.md) · [C](figures/figure-05/panel-c/initial_prompt.md) | [B (2)](figures/figure-05/panel-b/revision_prompts.md) · [C (1)](figures/figure-05/panel-c/revision_prompts.md) |

**Start with the graphical abstract.** Compare the [original prompt](figures/graphical-abstract/initial_prompt.md) with the [redesign](figures/graphical-abstract/revision_prompts.md) to see how the revised figure incorporates the review’s proposed reporting checklist.

## Revision notes

- **Graphical abstract** · One redesign added genomics, separated attention maps from structural contact maps and replaced the amino acid substitution example with a schematic of feature attribution. A full-width panel highlights four themes from the proposed reporting checklist. The maps and bars are illustrative.
- **Figure 3A** · Two edits updated the taxonomic data and aligned the colors with the legend. Entry counts and combined percentages for the four orders come from [Kirchhoff et al. (2026)](https://doi.org/10.1093/database/baag032). The share for all remaining orders is the complement of the published percentage.
- **Figure 3B** · One edit clarified the role of matched controls and the risk of shortcut learning.
- **Figure 5B** · Two edits distinguished model predictions from biological evidence and corrected residue highlighting.
- **Figure 5C** · One edit presented therapeutic applications as research proposals and identified outcomes that require experimental assessment.

## Image generation

Figures 1–5 were generated and edited using **Google Gemini (Nano Banana)**. The graphical abstract was generated using **OpenAI ChatGPT**. The [revision prompt](figures/graphical-abstract/revision_prompts.md) documents the redesign.

The repository banner is separate from the manuscript figures. Its illustration was generated with OpenAI’s image generation tool and combined with typography in SVG.

## Reading the archive

<details open>
<summary><strong>How to find and copy a prompt</strong></summary>

Choose a panel in the figure index. The number in parentheses gives the number of edits in that file. Select **Raw** on GitHub to copy the Markdown. If a file contains multiple revisions, follow them in order. Each edit refers to the preceding version of the artwork.

</details>

<details>
<summary><strong>How to interpret the records</strong></summary>

Initial prompts preserve earlier wording that may have changed during review. Revision prompts document requested changes. Editorial suggestions and unchecked review items are separate from the seven recorded edits. A dash indicates that no separate revision prompt is archived. Consult the manuscript, final artwork and cited publications for scientific claims.

</details>

<details>
<summary><strong>Archive scope and reproducibility</strong></summary>

This archive contains prompts and figure records. Artwork filenames identify the inputs or panels. The image files are excluded. Recreating an edit may require the preceding image. Changes in model versions and settings can also affect the output.

</details>

---

<p align="center"><a href="#figure-index">↑ Figure index</a> &nbsp; · &nbsp; <a href="https://github.com/AnasBedr/animal-venomics-figure-prompts/commits/main/">Commit history</a> &nbsp; · &nbsp; <a href="https://github.com/AnasBedr/animal-venomics-figure-prompts/issues">Report an issue</a></p>
