# brattley-math-7440-final-project

# Diffusion ORC and persistent homology in FlyWire

## Project Description
This project investigates diffusion Ollivier–Ricci curvature
as a multiscale filtration for persistent homology, with
an application to the FlyWire connectome.

Presentation: https://youtu.be/UfdfxUMd_Yk?si=FAz1ft8WP_HvjlGI

## Instructions
1. Open the supplied .ipynb notebook in Google Colab.
2. Select Runtime > Run all.
3. The notebook automatically installs additional dependencies,
   downloads the dataset, and generates the results.

## Data
FlyWire connectivity dataset, FAFB version 783. The dataset is downloaded automatically by the notebook.

## Numerical Parameters
Random seed: 42

Random-walk idleness: 0.5

Diffusion timescales: 1, 2, 3

Homology dimensions: 0, 1

Coefficient field: F2

Synthetic networks are used to validate the implementation.

## Dependencies

This project is implemented in Python 3 using Google Colab.
The following packages are required:

| Package | Purpose |
|---|---|
| NumPy | Numerical operations |
| Pandas | Data preprocessing and tabulation |
| SciPy | Sparse matrix operations, shortest-path distances, and statistical analysis |
| NetworkX | Graph construction and analysis |
| POT | Optimal transport and Wasserstein distance |
| GUDHI | Simplicial complexes and persistent homology |
| Matplotlib | Data visualization |
| Seaborn | Plot formatting |
| fafbseg | FlyWire anatomical visualization |
| tqdm | Computational progress tracking |

Most dependencies are preinstalled in Google Colab. Additional dependencies are installed in the first code cell.

No GPU, external datasets, or model training are required. The FlyWire connectivity dataset is downloaded automatically.

## Reproducing Results
The labeled notebook sections generate:
- Regional graph statistics
- FlyWire anatomical visualization
- Synthetic network validation
- Curvature distributions and summary statistics
- Persistence diagrams
- Normalized Betti curves
- Rank-based filtration comparisons

Figures and tables are exported to:
- /content/flywire_project/figures/
- /content/flywire_project/tables/
