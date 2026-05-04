# Los Angeles Crimes — Exploratory Data Analysis (EDA)

This project is a **notebook-based exploratory analysis** of a Los Angeles crime dataset (`crimes.csv`).  
The analysis is implemented in the Jupyter notebook **`ld.ipynb`** using **Pandas + Seaborn/Matplotlib**.

## What’s inside

- **`ld.ipynb`**: main analysis notebook
- **`crimes.csv`**: input dataset used by the notebook

## Dataset columns used (from `crimes.csv`)

The notebook loads the dataset and works with these key fields:

- **Date fields**: `Date Rptd`, `DATE OCC`
- **Time field**: `TIME OCC` (used to derive an “hour of day” feature)
- **Area**: `AREA NAME`
- **Crime type**: `Crm Cd Desc`
- **Victim**: `Vict Age`, `Vict Sex`, `Vict Descent`
- **Other**: `Weapon Desc`, `Status Desc`, `LOCATION`

## Questions explored in the notebook

The notebook focuses on a few high-signal EDA questions and visualizations, including:

- **When do crimes occur most often?**  
  - Extracts hour-of-day from `TIME OCC` and plots counts by hour.
- **Which areas have the most “night” crimes?**  
  - Filters crimes where `TIME OCC` is late night (after `2200`) or early morning (before `0359`) and plots counts by `AREA NAME`.
- **Which victim age groups are affected most?**  
  - Buckets `Vict Age` into age ranges and plots counts per age group.

## Requirements

The notebook imports and uses:

- `numpy`
- `pandas`
- `seaborn`
- `matplotlib`

Recommended: **Python 3.11+** (the notebook metadata shows Python 3.11).

## How to run

1. **Install dependencies**

```bash
python -m pip install -U numpy pandas seaborn matplotlib jupyter
```

2. **Open the notebook**

From the project folder:

```bash
jupyter notebook
```

3. **Run `ld.ipynb`**

- Make sure `crimes.csv` is in the **same folder** as `ld.ipynb`
- Run cells top-to-bottom to reproduce the plots and results

## Notes

- `TIME OCC` is treated as text in the notebook and then converted to extract the hour component.
- This is an exploratory project: outputs are primarily **charts and summary counts** created inside the notebook.

