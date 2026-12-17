<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/header.svg">
  <img src="assets/venomics-motion.svg" width="100%" alt="AI in Animal Venomics — A viper and a scorpion flank a rotating neural network">
</picture>

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/venom-circle-static.svg">
    <img src="assets/venom-circle.svg" width="640" alt="Twelve venomous animals including a viper, scorpion, jellyfish, spider, cone snail, lionfish, wasp, stingray, centipede, octopus, Gila monster and sea anemone">
  </picture>
</p>

<h1 align="center">Artificial intelligence in animal venom research</h1>
<p align="center"><em>Advances, challenges and future directions</em></p>

<p align="center">
  <a href="#figure-index"><img src="assets/nav/figures.svg" alt="Figure index" height="40"></a>
  <a href="#revision-notes"><img src="assets/nav/history.svg" alt="Revisions" height="40"></a>
  <a href="#image-generation"><img src="assets/nav/source.svg" alt="Provenance" height="40"></a>
  <a href="https://github.com/AnasBedr/animal-venomics-figure-prompts/archive/refs/heads/main.zip"><img src="assets/nav/download.svg" alt="Download ZIP" height="40"></a>
</p>

<p align="center"><strong>11</strong> initial prompts &nbsp; · &nbsp; <strong>17</strong> revisions &nbsp; · &nbsp; <strong>5</strong> figures &nbsp; · &nbsp; <strong>1</strong> graphical abstract</p>

## Figure index

Select a figure to read its original record or a panel letter to open its prompt. Figures 2 and 4 each use one prompt for both panels. The [graphical abstract revision](figures/graphical-abstract/revision_prompts.md) includes the updated design prompt and attribution. The repository ZIP contains the archived records and prompts. Manuscript artwork is excluded.

| Figure | Topic | Initial | Revisions |
| :--- | :--- | :--- | :--- |
| [Graphical abstract](figures/graphical-abstract/README.md) | Artificial intelligence in animal venom research | [Prompt](figures/graphical-abstract/initial_prompt.md) | [Redesign (1)](figures/graphical-abstract/revision_prompts.md) |
| [Figure 1](figures/figure-01/README.md) | Peptide sequences and structural representations | [A](figures/figure-01/panel-a/initial_prompt.md) · [B](figures/figure-01/panel-b/initial_prompt.md) · [C](figures/figure-01/panel-c/initial_prompt.md) | [A (1)](figures/figure-01/panel-a/revision_prompts.md) · [B (1)](figures/figure-01/panel-b/revision_prompts.md) · [C (1)](figures/figure-01/panel-c/revision_prompts.md) |
| [Figure 2](figures/figure-02/README.md) | Geometric graphs and multimodal representations | [A and B](figures/figure-02/initial_prompt.md) | [A and B (1)](figures/figure-02/revision_prompts.md) |
| [Figure 3](figures/figure-03/README.md) | Taxonomic coverage and negative controls | [A](figures/figure-03/panel-a/initial_prompt.md) · [B](figures/figure-03/panel-b/initial_prompt.md) | [A (3)](figures/figure-03/panel-a/revision_prompts.md) · [B (2)](figures/figure-03/panel-b/revision_prompts.md) |
| [Figure 4](figures/figure-04/README.md) | Sequence partitioning and functional annotation | [A and B](figures/figure-04/initial_prompt.md) | [A and B (1)](figures/figure-04/revision_prompts.md) |
| [Figure 5](figures/figure-05/README.md) | Explainability and proposed applications | [A](figures/figure-05/panel-a/initial_prompt.md) · [B](figures/figure-05/panel-b/initial_prompt.md) · [C](figures/figure-05/panel-c/initial_prompt.md) | [A (1)](figures/figure-05/panel-a/revision_prompts.md) · [B (3)](figures/figure-05/panel-b/revision_prompts.md) · [C (2)](figures/figure-05/panel-c/revision_prompts.md) |

**Start with the graphical abstract.** Compare the [original prompt](figures/graphical-abstract/initial_prompt.md) with the [redesign](figures/graphical-abstract/revision_prompts.md) to see how the revised figure incorporates the review’s proposed reporting checklist.

## Revision notes

The 17 revisions comprise seven earlier edits and ten later updates. The archive contains six earlier prompt texts and ten reconstructed editing prompts. The earlier Figure 3B edit is documented by summary only, giving **16 available revision prompts**.

- **Graphical abstract · 1 revision** — The redesign added genomics, separated attention and contact maps, and replaced the substitution example with an attribution chart. The four checklist themes summarize Table 2.
- **Figure 1 · 3 revisions** — Panel A aligns both matrices and corrects the one-hot encoding. Panel B shows context-dependent embeddings and mean pooling. Panel C corrects the electrostatic legend and identifies the independent synthetic distance map.
- **Figure 2 · 1 revision** — The combined revision corrects graph connections and clarifies that the axes illustrate orientation alone. Panel B labels multimodal integration and its applications as conceptual.
- **Figure 3 · 5 revisions** — Panel A updates the data, aligns the legend and redraws the bars to scale using [Kirchhoff et al. (2026)](https://doi.org/10.1093/database/baag032). Panel B qualifies the shortcut-learning comparison and explains that negative status depends on the endpoint assessed.
- **Figure 4 · 1 revision** — The combined revision uses neutral cluster names, distinguishes fitting, selection and evaluation, and qualifies the interpretation of broad functional labels.
- **Figure 5 · 6 revisions** — Panel A separates illustrative inputs. Panel B distinguishes predictions from biological evidence, adds chart scales and shows reconstruction. Panel C identifies proposed applications and the need for experimental evaluation.

## Image generation

**Google Gemini (Nano Banana)** generated the original illustrations for Figures 1–5. **OpenAI ChatGPT** assisted with the subsequent revisions, including programmatic redrawing of labels, charts and diagrams for the high-resolution PNGs. The [graphical abstract redesign](figures/graphical-abstract/revision_prompts.md) was generated with **OpenAI ChatGPT**.

The repository banner is separate from the manuscript figures. Its illustration was generated with OpenAI’s image generation tool and combined with typography in SVG. The animated version adds a rotating network, a tongue flick and a droplet at the stinger. The rotating gallery features twelve stylized examples of venomous animals. [Static banner](assets/header.svg) · [Static gallery](assets/venom-circle-static.svg).

## Reading the archive

<details open>
<summary><strong>How to find and copy a prompt</strong></summary>

Choose a panel in the figure index. Numbers in parentheses count revisions for each panel or combined figure. Figures 2 and 4 each have one combined revision covering both panels. Select **Raw** on GitHub to copy the Markdown. If a file contains multiple revisions, follow them in order. The latest reconstructed prompt for each numbered figure or panel consolidates the edits made to that version.

</details>

<details>
<summary><strong>How to interpret the records</strong></summary>

Initial prompts preserve the original wording. Sections titled “Latest revision” reconstruct the changes visible in the updated artwork. They are summaries written as editing instructions. The count excludes unused suggestions and intermediate exports. The first Figure 3B revision is included because the original index describes it, although the original prompt text is missing. Consult the manuscript, final artwork and cited publications for scientific claims.

</details>

<details>
<summary><strong>Archive scope and reproducibility</strong></summary>

This archive contains prompts and figure records. Artwork filenames identify the inputs or panels. The image files are excluded. Recreating an edit may require the preceding image. Changes in model versions and settings can also affect the output.

</details>

---

<p align="center"><a href="#figure-index">↑ Figure index</a> &nbsp; · &nbsp; <a href="https://github.com/AnasBedr/animal-venomics-figure-prompts/commits/main/">Commit history</a> &nbsp; · &nbsp; <a href="https://github.com/AnasBedr/animal-venomics-figure-prompts/issues">Report an issue</a></p>
