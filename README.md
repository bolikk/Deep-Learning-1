# DLC Assignment 1: Leakage-Free Data Preparation and MLP-Based Intrusion Detection

## Team: Olzhas Yeltayev,Dastan Bakhralinov, Artur Galadiy

## Data
CIC-IDS2017, archive MachineLearningCSV.zip (official CIC page), md5 checked.
The dataset is NOT in this repository. Put the 8 CSV files in one folder and set
the environment variable DLC_DATA_DIR to that folder
(default in the notebook: /content/drive/MyDrive/dls).
Intermediate files are written to DLC_DATA_DIR/processed.

## How to run
1. Open DLC_Assignment1.ipynb in Google Colab (or Jupyter).
2. Run the cells one by one, top to bottom: Setup, Task 1 ... Task 6.
3. After a Colab restart: run Setup, then the cell "Resume from saved files"
   instead of Tasks 1 and 2 (Task 6 needs the raw table: run the loading cell of Task 1 again).

## Seeds
SEED = 42 (numpy, torch, random, scikit-learn). MLP: seeds 42, 43, 44.

## Versions
Python 3.13.18, numpy 2.4.6, pandas 2.2.3, scikit-learn 1.6.1, torch 2.14.1 (CPU)

## Hardware and run time
Google Colab, CPU only (device: cpu), 12.7 GB RAM. <fill in: total run time>
MLP training: about 7 min per seed (3 seeds: 1315 s).

## Files
- DLC_Assignment1.ipynb: all tasks with outputs
- report/: report (PDF)
- screenshots/: evidence for Appendix A
