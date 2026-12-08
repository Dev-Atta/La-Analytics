# Cricket Analytics with Linear Algebra

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Made%20with-Jupyter-orange.svg)](https://jupyter.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Enabled-013243.svg)](https://numpy.org/)

A two-part linear algebra project analyzing men's T20 international cricket data. The notebooks implement and compare core numerical linear algebra methods using NumPy, pandas, scikit-learn, and Matplotlib.

## Project information

| Item | Details |
|---|---|
| Course | Linear Algebra |
| Term | Fall 2026 |
| Dataset | Men's T20Is, 2024–January 2025 |
| Variant | 5 |
| Random seed | 605 |

```text
Roll-number sum: 250746 + 250859 = 501605
Variant:        501605 mod 8 = 5
Seed:           501605 mod 1000 = 605
```

## Repository contents

| File | Description |
|---|---|
| [`part_A.ipynb`](./part_A.ipynb) | Least squares, QR factorization, gradient descent, TV-projection, and model diagnostics |
| [`part_B.ipynb`](./part_B.ipynb) | Eigenvalue methods, PCA, Fisher's LDA, spectral partitioning, and vector search |
| [`report.pdf`](./report.pdf) | Written report containing the analysis and results |
| [`requirements.txt`](./requirements.txt) | Required Python packages |

## What the project covers

### Part A — Cricket score prediction

The first innings data is used to predict `final_total` from the state of a match after 10 overs.

- Least-squares solution through normal equations
- Least-squares solution through modified Gram–Schmidt QR factorization
- Batch gradient descent with convergence diagnostics
- Comparison against scikit-learn's linear regression
- Multicollinearity and condition-number analysis
- Ridge-style TV projection
- Residual plots and numerical error comparisons

### Part B — Batter analysis and dimensionality reduction

A standardized sample of 140 batters is analyzed using 12 batting features.

- Rayleigh quotient calculations
- Power iteration
- Rayleigh quotient iteration
- Principal component analysis (PCA)
- Fisher's linear discriminant analysis (LDA)
- Spectral graph partitioning
- Cosine-similarity vector search
- Comparison of computed eigenvectors with library implementations

## Dataset setup

The notebooks expect the course data pack to be placed in the repository:

```text
data/
└── variant_5/
    ├── innings.csv
    └── batters.csv
```

- `innings.csv` contains completed first-innings T20I matches and match-state features.
- `batters.csv` contains 150 batters and 12 standardized batting features.

The data pack is not included in this repository. Obtain it from the course instructor or assignment package, then place both files in the directory structure shown above.

## Installation

Use Python **3.10 or newer**.

### 1. Create a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS/Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 2. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Core dependencies include NumPy, pandas, Matplotlib, seaborn, scikit-learn, and Jupyter.

## Running the notebooks

From the repository root, start Jupyter:

```bash
jupyter notebook
```

Open and run `part_A.ipynb` and `part_B.ipynb` from **top to bottom**. The notebooks are independent and may be run in either order.

### Command-line execution

To execute both notebooks and save the updated outputs in place:

```bash
jupyter nbconvert --to notebook --execute --inplace part_A.ipynb
jupyter nbconvert --to notebook --execute --inplace part_B.ipynb
```

## Outputs

- Numerical tables and results are printed directly in the notebooks.
- Plots and figures are saved automatically under `figs/`.
- Notebook cell outputs are preserved for easy review.
- Both parts use `SEED = 605`, keeping random selections and most numerical results reproducible.

Wall-clock measurements in timing experiments may vary between machines and runs; computed values should otherwise remain consistent.

## Reproducibility notes

- Random sampling uses `random_state=605`.
- NumPy operations use `np.random.seed(605)` or `np.random.default_rng(605)` where applicable.
- PCA and eigenvector sign conventions may differ between implementations; the notebooks account for sign ambiguity when comparing results.
- Run the notebooks from the repository root so relative paths to `data/variant_5/` and `figs/` resolve correctly.

## License

This project was created for an academic linear algebra assignment. Add or update this section if you reuse or publish the repository outside the course.
