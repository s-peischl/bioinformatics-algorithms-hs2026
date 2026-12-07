# Bioinformatics Algorithms — HS 2026

Course materials for **Bioinformatics Algorithms**, University of Bern (HS 2026).

This repository is meant for **students**: clone it, open the Quarto slides, and add your own notes.

## Currently available

- **Week 1** — Algorithms, recursion, complexity (`Slides/01-complexity.qmd`, [PDF](Slides/01-complexity.pdf))
  - Lab: `Slides/labs/01-fib.ipynb`
- **Week 2** — Hard problems and greedy ideas (`Slides/02-hard-problems.qmd`, [PDF](Slides/02-hard-problems.pdf))
  - Lab: `Slides/labs/02-tsp.ipynb` (TSP + genetic algorithm + interval scheduling)
- **Week 3** — Dynamic programming: tourist + alignment (`Slides/03-dynamic-programming.qmd`, [PDF](Slides/03-dynamic-programming.pdf))
  - Labs: `Slides/labs/03-tourist.ipynb`, `Slides/labs/04-nw.ipynb`
- **Week 4** — DP variants: linear memory, RNA folding, HMMs (`Slides/04-dp-variants.qmd`, [PDF](Slides/04-dp-variants.pdf))
  - Lab: `Slides/labs/04-dp-variants.ipynb`
- **Week 5** — Exhaustive search and branch-and-bound (`Slides/05-search-trees.qmd`, [PDF](Slides/05-search-trees.pdf))
  - Lab: `Slides/labs/05-search.ipynb`
- **Week 6** — Greedy algorithms and approximation (`Slides/06-greedy.qmd`, [PDF](Slides/06-greedy.pdf))
  - Lab: `Slides/labs/06-greedy.ipynb` (needs `matplotlib`)
- **Week 7** — Graphs: genome assembly, Euler vs Hamilton (`Slides/07-graphs.qmd`, [PDF](Slides/07-graphs.pdf))
  - Lab: `Slides/labs/07-graphs.ipynb` (needs `matplotlib`)
- **Week 8** — Suffix trees and suffix arrays: exact matching, repeats (`Slides/08-suffix-trees.qmd`, [PDF](Slides/08-suffix-trees.pdf))
  - Lab: `Slides/labs/08-suffix.ipynb`
- **Week 9** — Burrows–Wheeler transform: inversion, backward search, haplotype breakpoints (`Slides/09-bwt.qmd`, [PDF](Slides/09-bwt.pdf))
  - Lab: `Slides/labs/09-bwt.ipynb`
- **Week 10** — Algorithms on trees: neighbour-joining, bootstrap, parsimony, likelihood, Bayesian trees, the coalescent (`Slides/10-trees.qmd`, [PDF](Slides/10-trees.pdf))
  - Lab: `Slides/labs/10-trees.ipynb`
- **Week 11** — Clustering and projection: hierarchical clustering, k-means, principal components, single-cell groups (`Slides/11-clustering.qmd`, [PDF](Slides/11-clustering.pdf))
  - Lab: `Slides/labs/11-kmeans.ipynb` (needs `matplotlib`, `numpy`)
- **Week 12** — Linear separators and kernels: the perceptron, the widest strip, kernels, course review (`Slides/12-separators.qmd`, [PDF](Slides/12-separators.pdf))
  - Lab: `Slides/labs/12-svm.ipynb` (needs `matplotlib`, `numpy`)

Later weeks will be added as the course progresses.

## How to use

1. Clone this repo (or download the ZIP from GitHub).
2. Open the week's `.qmd` in [VS Code](https://code.visualstudio.com/) / Cursor, or any editor.
3. Add your notes **in the `.qmd` file** as you follow the lecture, for example:
   - ordinary Markdown paragraphs or bullet lists
   - HTML comments that do not show when rendered: `<!-- your note -->`
   - Quarto speaker notes (visible in presenter mode):

     ```markdown
     ::: notes
     My reminder for the exam.
     :::
     ```
4. Optional: render the slides locally

   ```bash
   cd Slides
   quarto render 03-dynamic-programming.qmd
   ```

5. Open the lab notebooks in VS Code / Jupyter (Select Kernel → Run All):
   - Week 1: `Slides/labs/01-fib.ipynb`
   - Week 2: `Slides/labs/02-tsp.ipynb` (needs `matplotlib` for the genetic-algorithm animation)
   - Week 3: `Slides/labs/03-tourist.ipynb` and `Slides/labs/04-nw.ipynb`
   - Week 4: `Slides/labs/04-dp-variants.ipynb`
   - Week 5: `Slides/labs/05-search.ipynb`
   - Week 6: `Slides/labs/06-greedy.ipynb` (needs `matplotlib`)
   - Week 7: `Slides/labs/07-graphs.ipynb` (needs `matplotlib`)
   - Week 8: `Slides/labs/08-suffix.ipynb`
   - Week 9: `Slides/labs/09-bwt.ipynb`
   - Week 10: `Slides/labs/10-trees.ipynb`
   - Week 11: `Slides/labs/11-kmeans.ipynb` (needs `matplotlib`, `numpy`)
   - Week 12: `Slides/labs/12-svm.ipynb` (needs `matplotlib`, `numpy`)

## Course

Instructor: Stephan Peischl · University of Bern  
Slides are also posted on ILIAS. This repo is the editable source for your notes.
