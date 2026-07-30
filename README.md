# Graphs and Graph Neural Networks (GNNs)

Guest lecture materials on graphs and graph neural networks, presented as a Jupyter notebook (`graphs_and_gnns_cmu.ipynb`) with accompanying figures in `img/`.

The notebook covers graph representations, traditional graph machine learning, node embeddings (including random-walk approaches), and the core ideas behind graph neural networks (message passing, propagation and aggregation, and GNN design choices).

## Getting started

### Option 1: Conda (recommended)

```bash
conda env create -f environment.yml
conda activate graphs-and-gnns
jupyter notebook graphs_and_gnns_cmu.ipynb
```

### Option 2: pip + venv

```bash
python3 -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook graphs_and_gnns_cmu.ipynb
```

## Using the notebook

- Run cells in order from the top (`Shift+Enter` runs the current cell and advances). Later cells depend on imports and variables defined earlier, so use **Kernel → Restart & Run All** if you want a clean end-to-end run.
- The notebook loads figures from the `img/` directory using relative paths, so launch Jupyter from the repository root (or open the notebook from within it) so the images render correctly.
- Dependencies are lightweight: NumPy, SciPy, Matplotlib, and NetworkX — no GPU or deep learning framework is required.

## Repository layout

```
├── graphs_and_gnns_cmu.ipynb   # The lecture notebook
├── img/                        # Figures used in the notebook
├── environment.yml             # Conda environment specification
├── requirements.txt            # pip requirements
└── README.md
```
