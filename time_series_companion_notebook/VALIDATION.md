# Portable notebook validation — December 27, 2026

**15/15 notebooks completed; 16/16 automated checks passed.**
The run used a fresh Python process for each notebook from a directory
containing only the 15 notebooks and the fixed data directory. Every code
cell executed in sequence, including the econometric, supervised learning
and LSTM experiments. A separate Jupyter kernel integration test was not run.
All 21 regenerated CSVs numerically matched their original manuscript
counterparts exactly; non-warning text columns also matched. Historical
displayed outputs remain as originally recorded, apart from obsolete source
metadata in the extended Chapter 7 setup cell. Execution dates, timing and
output paths may differ on re-run.

| Notebook | Standalone execution |
|---|---|
| ch01.ipynb | Pass |
| ch02.ipynb | Pass |
| ch03.ipynb | Pass |
| ch04.ipynb | Pass |
| ch05.ipynb | Pass |
| ch06.ipynb | Pass |
| ch07_extended_validation.ipynb | Pass |
| ch07_paris_arima.ipynb | Pass |
| ch08.ipynb | Pass |
| ch09.ipynb | Pass |
| ch10.ipynb | Pass |
| ch11_features.ipynb | Pass |
| ch11_models.ipynb | Pass |
| ch12.ipynb | Pass |
| ch13.ipynb | Pass |

The original model design, hyperparameters, label alignment and splits,
LaTeX source, archived outputs and final PDF have not changed.
The two Chapter 13 model-output inputs are archive extracts, not regenerated
data or future-information features. Package versions are recorded in
the project provenance and requirements. See the data inventory for source hashes.
