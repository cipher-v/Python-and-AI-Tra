# Python and AI Training

Titanic passenger exploratory data analysis for the Jupyter and EDA practicals.

## Files

- `titanic_eda.ipynb` — executable notebook with figures, observations and comments
- `data/titanic.csv` — 891 passenger records from the [Seaborn example dataset](https://github.com/mwaskom/seaborn-data/blob/master/titanic.csv)
- `requirements.txt` — analysis dependencies

## Run locally

From the repository root, create and activate a Python environment, then run:

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

Open `titanic_eda.ipynb`, then restart the kernel and run all cells. The notebook loads the local CSV by default. The public source URL is a fallback when the notebook is used on its own.

Dataset blob SHA: `5ca531f5d70ce01e61bd7cf8b9f02b016dad4cd0` (Seaborn GitHub repository).

The analysis is descriptive and does not treat associations as causal effects.
