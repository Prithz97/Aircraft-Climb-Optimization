# Aircraft Climb Trajectory Optimization

This repository contains the implementation and dataset used for my MSc AI thesis:  
**"Surrogate-Based Optimization of Aircraft Climb Trajectories Using LSTM and CMA-ES"**

## Contents
- `FINAL_CODE_.ipynb` – Jupyter Notebook with preprocessing, model training, and optimization experiments.  
- `B737_valid.csv.xz` – Filtered dataset from the OpenSky Climbing Aircraft Dataset used in this study.  

## How to Run
1. Install requirements (PyTorch, DEAP, CMA-ES, pandas, numpy):
   ```bash
   pip install torch deap cma pandas numpy
(or run directly in Google Colab with GPU support).

Open the notebook:

bash
Copy
Edit
jupyter notebook FINAL_CODE_.ipynb
Execute sections:

EDA

Experiment 1: FNN + GA

Experiment 2: LSTM + CMA-ES

Experiment 3: Multi-output LSTM + Calibration

Results
Experiment 1: ~0% fuel savings (baseline FNN + GA)

Experiment 2: ~26% theoretical fuel savings (LSTM + CMA-ES)

Experiment 3: ~2.2% calibrated operational savings (multi-output surrogate)

Dataset
The dataset (B737_valid.csv.xz) is derived from the OpenSky Climbing Aircraft Dataset 

Note: This dataset is stored with Git LFS due to size (>100 MB).
Make sure you have Git LFS installed before cloning:

bash
Copy
Edit
git lfs install
Thesis
This repository accompanies my MSc thesis submission.
Selected code snippets are included in the thesis appendix, with the complete implementation hosted here.