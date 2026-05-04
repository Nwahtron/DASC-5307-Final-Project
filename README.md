# Gaia DR3 Final Project Models

This repository contains a supervised machine-learning project using Gaia DR3 stellar data. The project builds four models:

1. **Traditional regression model:** Polynomial Ridge Regression  
2. **ANN regression model:** PyTorch multilayer perceptron regressor  
3. **Traditional classification model:** Multinomial Logistic Regression  
4. **ANN classification model:** PyTorch multilayer perceptron classifier  

The regression task predicts stellar effective temperature, `teff_gspphot`, in Kelvin. The classification task converts `teff_gspphot` into three temperature classes: `Cool`, `Solar_like`, and `Hot`.

---

## Project Files

Recommended files:

```text
Final Project Models Gaia DR3.ipynb
README.md
```

The notebook performs the full workflow:

```text
Gaia DR3 query or cached CSV load
↓
data cleaning
↓
feature engineering
↓
train / validation / test split
↓
traditional regression model
↓
ANN regression model
↓
traditional classification model
↓
ANN classification model
↓
model comparison and saved outputs
```

The script/notebook may also create these local files after running:

```text
gaia_dr3_25000_stars.csv
gaia_project_outputs/model_comparison.csv
gaia_project_outputs/test_predictions.csv
```

The CSV cache is created so the Gaia Archive does not need to be queried every time the notebook is run.

---

## Python Environment Setup

This project was designed for Python 3.10 or 3.11. It can be run in Jupyter Notebook, JupyterLab, Google Colab, or a local Python environment.

### Option 1: Local setup with `venv`

From the project directory, create and activate a virtual environment:

```bash
python -m venv .venv
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install the required packages:

```bash
pip install numpy pandas matplotlib scikit-learn torch astroquery astropy jupyter ipykernel
```

Then launch Jupyter:

```bash
jupyter notebook
```

Open:

```text
Final Project Models Gaia DR3.ipynb
```

and run the notebook from top to bottom.

### Option 2: Google Colab setup

Upload the notebook to Google Colab and run the following setup cell before the main code if any packages are missing:

```python
!pip install astroquery astropy scikit-learn torch pandas numpy matplotlib
```

Colab already includes many scientific Python packages, but `astroquery` may need to be installed manually.

---

## Reproduction Steps

To reproduce the results, run the notebook cells in order.

### Step 1: Set random seeds

The notebook sets random seeds for NumPy, Python, and PyTorch so that the train/test split and neural-network training are more reproducible:

```python
SEED = 42
np.random.seed(SEED)
random.seed(SEED)
torch.manual_seed(SEED)
```

If CUDA is available, the notebook also seeds GPU operations.

### Step 2: Load or query Gaia DR3

The notebook checks whether the cached file already exists:

```text
gaia_dr3_25000_stars.csv
```

If the file exists, it loads the CSV directly. If the file does not exist, the notebook queries Gaia DR3 through `astroquery.gaia.Gaia.launch_job_async()` and then saves the returned table to the CSV cache.

To force a fresh Gaia query, delete:

```text
gaia_dr3_25000_stars.csv
```

and rerun the notebook.

### Step 3: Feature engineering

The notebook creates astrophysically motivated features from Gaia DR3 measurements. These include:

```text
absolute_g_mag
vt_kms
sin_l
cos_l
sin_b
cos_b
abs_b
bp_rp_sq
bp_g_sq
g_rp_sq
color_mag_interaction
log_parallax
log_vt
reduced_pm_g
```

These engineered features are used because stellar temperature is strongly connected to Gaia color, brightness, distance, and color-magnitude structure.

### Step 4: Define targets

The regression target is:

```text
teff_gspphot
```

The classification target is derived from `teff_gspphot`:

```text
Cool:       teff_gspphot < 5000 K
Solar_like: 5000 K <= teff_gspphot < 6500 K
Hot:        teff_gspphot >= 6500 K
```

The target variable `teff_gspphot` is not included as an input feature because that would cause target leakage.

### Step 5: Split the data

The notebook uses a train / validation / test split:

```text
70% training
15% validation
15% testing
```

The split is stratified using the classification labels so that the rare `Hot` class is represented in each subset.

### Step 6: Train the four models

The notebook trains four models:

```text
Polynomial Ridge Regression
ANN Regressor
Logistic Regression
ANN Classifier
```

The traditional models use scikit-learn pipelines with imputation, scaling, and cross-validation. The ANN models use PyTorch, mini-batch training, dropout, weight decay, and early stopping.

### Step 7: Evaluate final test performance

The regression models are evaluated using:

```text
RMSE
MAE
R²
```

The classification models are evaluated using:

```text
accuracy
macro F1
classification report
confusion matrix
```

Macro F1 is especially important because the `Hot` class is much smaller than the `Cool` and `Solar_like` classes.

### Step 8: Review saved outputs

After running successfully, the notebook may save output files in:

```text
gaia_project_outputs/
```

The main comparison file is:

```text
gaia_project_outputs/model_comparison.csv
```

The prediction file is:

```text
gaia_project_outputs/test_predictions.csv
```

---

## Gaia DR3 Access Instructions

The notebook accesses Gaia DR3 using the Python package `astroquery`.

### Install Gaia access dependencies

```bash
pip install astroquery astropy
```

### Import the Gaia module

```python
from astroquery.gaia import Gaia
```

### Query Gaia DR3 using ADQL

Gaia Archive queries are written using ADQL, the Astronomical Data Query Language. ADQL is similar to SQL but designed for astronomical table queries.

The project query uses:

```sql
FROM gaiadr3.gaia_source
```

and selects columns such as:

```text
source_id
ra
dec
l
b
parallax
parallax_over_error
pmra
pmdec
pm
phot_g_mean_mag
phot_bp_mean_mag
phot_rp_mean_mag
bp_rp
bp_g
g_rp
ruwe
astrometric_excess_noise
visibility_periods_used
teff_gspphot
```

### Run an asynchronous Gaia query

The notebook uses an asynchronous query:

```python
job = Gaia.launch_job_async(query)
results = job.get_results()
df = results.to_pandas()
```

Asynchronous jobs are preferred for larger queries because the server starts a job, waits for the query to finish, and then lets Python retrieve the results.

### Gaia account requirements

A Gaia account is not required for the public query used in this project. Public Gaia TAP access allows ADQL queries. Authenticated access is only needed for special workflows such as persistent server-side results, private uploaded tables, and some cross-match operations.

### Query cache behavior

The notebook avoids unnecessary repeated queries by using a local CSV cache. The logic is:

```python
from pathlib import Path

cache_file = Path("gaia_dr3_25000_stars.csv")

if cache_file.exists():
    df = pd.read_csv(cache_file)
else:
    job = Gaia.launch_job_async(query)
    results = job.get_results()
    df = results.to_pandas()
    df.to_csv(cache_file, index=False)
```

This makes the project easier to reproduce and prevents repeated load on the Gaia Archive.

---

## Model Summary

### Polynomial Ridge Regression

This is the traditional regression baseline. It uses polynomial features and Ridge regularization.

Key hyperparameters:

```text
Polynomial degree grid: [1, 2]
Ridge alpha grid: np.logspace(-2, 3, 11)
Cross-validation: 5-fold
Scoring: negative mean squared error
Best degree: 2
Best alpha: approximately 31.6228
```

### ANN Regressor

This is the neural-network regression model.

Architecture:

```text
input_dim → 128 → ReLU → Dropout(0.20)
128 → 64 → ReLU → Dropout(0.20)
64 → 1
```

Key hyperparameters:

```text
Loss: MSELoss
Optimizer: Adam
Learning rate: 0.001
Weight decay: 0.0001
Batch size: 256
Max epochs: 150
Early stopping patience: 15
```

### Logistic Regression

This is the traditional classification baseline.

Key hyperparameters:

```text
Imputation: median
Scaling: StandardScaler
Class weighting: balanced
C grid: [0.01, 0.03, 0.1, 0.3, 1, 3, 10, 30, 100]
Cross-validation: 5-fold
Scoring: macro F1
Best C: 100
```

### ANN Classifier

This is the neural-network classification model.

Architecture:

```text
input_dim → 128 → ReLU → Dropout(0.25)
128 → 64 → ReLU → Dropout(0.25)
64 → 3 logits
```

Key hyperparameters:

```text
Loss: CrossEntropyLoss
Optimizer: Adam
Learning rate: 0.001
Weight decay: 0.0001
Batch size: 256
Max epochs: 150
Early stopping patience: 15
Hot-class threshold tuning: validation set
Best Hot threshold: 0.70
```

---

## Expected Results

Exact values may vary slightly depending on package versions, hardware, and whether the same cached Gaia file is used. A representative run produced approximately:

| Task | Model | RMSE | MAE | R² | Accuracy | Macro F1 |
|---|---|---:|---:|---:|---:|---:|
| Regression | Polynomial Ridge Regression | 380.82 K | 241.05 K | 0.817 | N/A | N/A |
| Regression | ANN Regressor | 323.21 K | 197.23 K | 0.868 | N/A | N/A |
| Classification | Logistic Regression | N/A | N/A | N/A | 0.818 | 0.661 |
| Classification | ANN Classifier | N/A | N/A | N/A | 0.905 | 0.774 |

The ANN models are expected to outperform the traditional machine-learning baselines on both tasks.

---

## Troubleshooting

### `ModuleNotFoundError: No module named 'astroquery'`

Install astroquery:

```bash
pip install astroquery
```

### Gaia query is slow

The first run may take several minutes because it must contact the Gaia Archive. After the first successful run, the notebook should load the cached CSV instead.

### Re-running gives slightly different ANN results

Neural networks can show small differences because of stochastic training, mini-batch ordering, and hardware differences. The notebook sets random seeds, but exact reproducibility can still vary across systems.


### CUDA is not available

The notebook automatically falls back to CPU:

```python
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
```

The models will still run on CPU, but training may take longer.

---

## Notes on Scientific Interpretation

The project predicts and classifies Gaia-derived effective temperature. Because `teff_gspphot` is itself an astrophysical parameter estimated by Gaia pipelines, the models are learning to reproduce Gaia temperature estimates from other Gaia observables rather than measuring stellar temperature independently.

The most important predictors are expected to be Gaia color indices, apparent magnitude, absolute magnitude, and color-magnitude interactions. These features are physically meaningful because stellar temperature controls the spectral energy distribution of a star, which affects color and brightness measurements.

The classification task is imbalanced because the `Hot` class is rare. Therefore, macro F1, precision, recall, and confusion matrices should be reported alongside accuracy.
