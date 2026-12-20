# Social Innovation and the Energy Transition — Energy Data Analysis

This repository contains an exploratory data-analysis notebook and a Persian methodology note about social innovation and the energy transition. The reproducible part is a single Jupyter notebook, `Enegy.ipynb`, that analyzes **Our World in Data (OWID)** energy data for **Iran, Germany, and Japan (2000–2023)** with ARIMA forecasts, K-Means clustering, and a Random Forest regressor.

> **Scope note:** The repository contains quantitative analysis code and a methodology document. It does **not** contain a completed mixed-methods study, qualitative interview data, saved model artifacts, or a policy roadmap dataset.

---

## Repository Contents

| File | Description |
|---|---|
| `Enegy.ipynb` | Main Jupyter notebook; one executed code cell (~150 lines) with embedded outputs/figures |
| `Methods.docx` | Persian methodology document describing a proposed mixed-methods research design |
| `owid-energy-data.csv` | Raw OWID energy dataset (21,812 data rows × 129 columns, ~8.36 MB) |
| `processed_energy_data.csv` | Filtered dataset saved by the notebook (72 rows: 3 countries × 24 years, 129 columns) |
| `README.md` | This documentation |

No `requirements.txt`, `LICENSE`, `CITATION.cff`, tests, CI workflow, trained model files, `models/`, `results/`, or `reports/` directories exist in the repository.

---

## What the Notebook Actually Implements

### 1. Data loading and preprocessing

- Reads `owid-energy-data.csv`.
- Filters `country` to `Iran`, `Germany`, and `Japan` and `year` to `2000–2023`.
- Linearly interpolates selected numeric columns (`limit_direction='both'`) and drops rows missing `renewables_share_energy`, `energy_per_gdp`, or `fossil_share_energy`.
- The processed frame is written to `processed_energy_data.csv`. The notebook does not read that processed file back.

### 2. ARIMA time-series forecasts

- Fits `ARIMA(1, 1, 1)` separately for each country and each metric:
  - `renewables_share_energy`
  - `energy_per_gdp`
- Forecasts 7 steps (`2024–2030`) for each series.
- Saves/display plots named `<Country>_<column>_arima.png` when executed (plots are embedded in notebook outputs and are not committed as files).
- The order `(1, 1, 1)` is fixed; the notebook does not perform AIC/BIC order selection.

### 3. K-Means clustering (2023)

- Uses `StandardScaler` on four 2023 features:
  - `renewables_share_energy`
  - `fossil_share_energy`
  - `energy_per_capita`
  - `gdp`
- Runs `KMeans(n_clusters=3, random_state=42)`.
- Reported assignments in the notebook output:

| Country | Cluster |
|---|---:|
| Iran | 0 |
| Germany | 1 |
| Japan | 2 |

With three countries and three clusters (one observation per country), every country is assigned its own cluster. This output does **not** establish meaningful similarity between countries or identify a benchmarking partner.

### 4. Random Forest regression

- Target: `renewables_share_energy`
- Features: `population`, `gdp`, `solar_consumption`, `wind_consumption`, `hydro_consumption`
- Split by year: training on `year < 2020`, testing on `year >= 2020`
- `StandardScaler` + `RandomForestRegressor(n_estimators=100, random_state=42)`
- Notebook-reported test metrics:
  - **Mean Squared Error:** `10.68`
  - **R² score:** `0.84`
- Saves/displays a feature-importance plot (`feature_importance.png`) when executed.
- This is a single small-sample train/test split (72 total country-year rows); no cross-validation or robustness checks are included.

### 5. Output saved by code

- `processed_energy_data.csv` is saved at the end of the notebook.

---

## About `Methods.docx`

`Methods.docx` describes a broader **proposed** mixed-methods design combining quantitative analysis with comparative case studies (Germany and Japan) and a qualitative literature review. Some items mentioned in the document are not implemented in `Enegy.ipynb` or stored in this repository, including:

- AIC/BIC-based ARIMA order optimization
- Elbow-method selection of the number of clusters
- Gradient Boosting models
- Qualitative data collection/analysis and comparative case-study outputs
- Policy recommendations or a transition roadmap dataset

Treat those parts as methodology notes/proposed future work, not as completed analyses in this repository.

---

## How to Run

### Prerequisites

- Python 3.11 recommended (the notebook metadata was created with Python 3.11)
- Jupyter Notebook or JupyterLab

There is no `requirements.txt`; install the libraries imported by the notebook:

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate

pip install pandas numpy statsmodels scikit-learn matplotlib seaborn jupyter
```

### Run the notebook

Run from the repository root because the notebook reads `owid-energy-data.csv` from the current working directory:

```bash
jupyter notebook Enegy.ipynb
```

Running the full notebook will display/save the ARIMA, clustering, and feature-importance figures and overwrite `processed_energy_data.csv`.

---

## Data Source

- **Our World in Data — Energy:** [https://ourworldindata.org/energy](https://ourworldindata.org/energy)
- Raw file in this repository: `owid-energy-data.csv` (coverage filtered by the notebook to 2000–2023 for Iran, Germany, and Japan).

---

## Limitations and Known Gaps

- Only one code cell/notebook implements the quantitative analysis; no separate reusable modules or saved models.
- No `requirements.txt` (dependency installation is manual) and no `LICENSE` or `CITATION.cff` yet.
- No automated tests and no CI.
- Qualitative/case-study claims in `Methods.docx` are not backed by code or data files in the repository.
- Clustering three countries into three clusters is descriptive only and should not be interpreted as evidence of similarity.
- The Random Forest result comes from one small train/test split without uncertainty estimates.
- The committed `processed_energy_data.csv` is an output artifact; the notebook does not consume it.
- The old README contained placeholder findings (e.g., `[Specific Trend]`, `[Cluster Group]`), nonexistent directories/files, and claims not supported by the notebook; this version replaces those claims with the implemented analysis and limitations.

---

## Contact

**Reza Ahmadi** — GitHub: [RezaSbu](https://github.com/RezaSbu)
