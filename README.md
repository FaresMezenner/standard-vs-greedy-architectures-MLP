# Local-Learning MLP Block Decomposition Experiment

This repository contains a Jupyter Notebook and this README describing experiments comparing local-learning MLP block decompositions with standard end-to-end MLPs.

## Contents
- `experiment_notebook.ipynb` : The notebook with all code, organized in cells (setup, definitions, small test, large sweep, analysis, plotting). It is ready to run in Google Colab.
- `README.md` : This document.

## How to use
1. Open the notebook (`experiment_notebook.ipynb`) from your Google Drive (right-click -> Open with -> Colab).
2. Run the first cell to mount Drive and install dependencies if needed.
3. Run the definitions cell to define the models and training functions.
4. Optionally run the "Small test" cell to confirm everything works.
5. Run the "Large sweep" cell to perform the experiments (heavy).
6. Use the analysis cells to load the saved CSV and produce plots.

## Notes
- Default results folder: `/content/drive/MyDrive/results_local_blocks`
- The symbolic multiplicative cost mapping is editable via `MULT_COST` in the notebook.
- The notebook uses CUDA streams for per-block parallel backward updates when a GPU is available.
