# Self-contained companion notebooks

All 15 notebooks are designed to run individually from this directory.
The adjacent `data_time_series_book/` contains every required input,
including the four recovered files listed in its `DATA_INVENTORY.md`.
The direct reads use relative paths, e.g.:

```python
import pandas as pd
df_nvidia = pd.read_csv("data_time_series_book/NVIDIA.csv")
df_paris = pd.read_csv("data_time_series_book/paris_temperature.csv")
df_hanoi = pd.read_excel("data_time_series_book/hanoi_daily.xlsx")
```

With Python 3.12, install the requirements in a fresh environment, then
launch Jupyter in this directory:

```sh
python -m pip install -r requirements.txt
python -m pip install jupyterlab
jupyter lab
```

Open any notebook and **Restart Kernel and Run All Cells**. No custom
project module, ZIP archive or previous notebook run is required.
Chapters 7 and 11 each have two notebooks. Chapter 11A teaches manual
pandas feature construction; Chapter 11B includes the same functions
locally, so it is independently executable. Chapter 13 uses frozen
model outputs shipped in the data folder, rather than requiring Chapters
11 and 12 to be rerun. New output CSVs and plots from reruns are saved
to `notebook_outputs/`.
The displayed original outputs correspond to the approved manuscript; the
portable revision changes how the data and helpers are accessed, not the
scientific experiments. Use the original pinned package versions and note
that different package versions/hardware may yield different numerical outputs.

The notebooks, their contents and data are supplied for the author's
teaching use. Obtain appropriate third-party data permissions before public
redistribution. The LaTeX manuscript and its archival code listings remain
unaltered.
