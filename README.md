# The Anatomy of Future Revenue
### Adaptive Machine Learning for Household Spending Prediction

**Aleksandr Ganichev · Huba Afreen Momin · Angela Poghosyan · Pranaufar Wiragusti**  
SolBridge International School of Business, Woosong University, Republic of Korea · 2026

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/angelpoghosyan/household-spending-prediction/blob/main/household_spending_prediction.ipynb)

**Research preprint:** [https://doi.org/10.5281/zenodo.25157984](https://doi.org/10.5281/zenodo.25157984)

## Research overview

Can 180 days of household purchase history predict the next 90 days of recorded retail sales? This study evaluates spending dynamics, model complexity and forecast reliability using 2,595,732 transaction lines from 2,500 households over 711 indexed days. The final retrospective rolling-origin comparison evaluates 15 model configurations over three nonoverlapping 90-day target periods (7,222 household-period forecasts).

Spending Dynamics-Aware Adaptive Regression (SDAR) combines a historical expenditure rule, six-feature Temporal Ridge regression and a two-stage expenditure forecast using household-dependent softmax weights. We compare the same experts with fixed and equal weights to isolate the value of adaptation.

## Methodology

1. Inspect the raw data and construct household-level RFM, spending, product and promotion features.
2. Explore distributions, correlations, regression diagnostics and alternative forecasting methods using the original development protocol.
3. Construct six 30-day expenditure blocks and evaluate the final models at cutoffs 441, 531 and 621, fitting only on matured historical outcomes.
4. Compare individual experts, adaptive and fixed-weight combinations, feature and component ablations, paired bootstrap intervals and prediction uncertainty.
5. Assess error heterogeneity and explanation fidelity using linear SHAP attributions and LIME.

![SDAR architecture](figures/sdar_architecture.png)

## Key findings

Arithmetic means of the three origin-specific scores (USD for MAE and RMSE):

| Model | R² | MAE | RMSE |
|---|---:|---:|---:|
| SDAR | 0.7695 | 171.24 | **257.99** |
| Global-weight ensemble | 0.7692 | 171.14 | 258.16 |
| Equal-weight ensemble | 0.7687 | 170.83 | 258.44 |
| Temporal Ridge | 0.7673 | 173.86 | 259.24 |
| Huber | 0.7671 | **170.33** | 259.33 |
| Historical baseline | 0.7394 | 176.95 | 274.21 |

SDAR reduces mean RMSE by 5.91% relative to the historical rule, but improves on the learned global-weight combination by only about $0.16 (0.064%). The paired bootstrap intervals for this incremental comparison include zero at every evaluation origin. Huber attains the lowest observed MAE. Historical and recent spending dominate the Ridge attributions. These findings concern prediction error, not increased revenue or causal marketing effects.

![Mean RMSE](figures/revised_rmse.png)

## Repository contents

| Path | Description |
|---|---|
| `household_spending_prediction.ipynb` | Unified exploratory and revised analysis notebook |
| `requirements.txt` | Recorded versions of main Python dependencies |
| `data/` | Dataset provenance, setup instructions and checksums |
| `results/` | Verified aggregate results and reproducibility checks |
| `figures/` | Research architecture and selected aggregate figures |
| `CITATION.cff` | Citation metadata |

## Reproduce the analysis

1. Open the notebook in Google Colab (CPU runtime) or Jupyter. The verified integrated run used Python 3.13.18; see [environment record](results/run_environment.json). Install the recorded dependencies when compatible (`pip install -r requirements.txt`); restart the kernel after updates if needed. If versions differ, record them and compare the results rather than assuming exact reproduction.
2. Obtain the five source CSV files from [Mendeley Data, version 1](https://doi.org/10.17632/7myy93ym6k.1). Follow [data setup instructions](data/README.md) to prepare the local folder or input ZIP. Input hashes are verified automatically.
3. Run all cells in order. Part A contains original EDA, model selection and chronological tests. Part B reconstructs features and runs the revised comparisons, uncertainty checks and explanations. Part C summarizes the findings. Grid searches and explanation loops are computationally intensive.
4. Compare the newly generated aggregate outputs in `household_spending_data/run/` with the archived aggregate files in `results/`. The optional export archive contains local outputs; do not commit it.

## Verification and limitations

The complete notebook was executed twice in Google Colab, including a fresh CPU run using only the five original CSV files. Both executions completed all 156 code cells without recorded errors and produced all 38 output files. The raw-only run reproduced 38,643 household-period feature rows and the same 300 stratified explanation cases. All 45 model-origin metric rows matched to numerical precision (maximum absolute RMSE difference: 1.14e-13 USD; MAE: 2.84e-14 USD; R²: zero). The earlier integrated execution also passed 144 archived feature-window checks. [Cross-run verification](results/reproduction_comparison.csv) records the comparisons without disclosing individual records. The cleared notebook retains the verified computational code. Optional archived checks are skipped when reference files are absent. Exact numerical reproduction may depend on package versions and the execution environment.

An earlier archived implementation yielded a different XGBoost mean RMSE (269.91 USD); both complete Colab executions reproduce 270.72 USD, the value reported here. Two unsuccessful legacy variants were excluded from the revised model comparison.

The analysis is retrospective, uses one retail panel, includes recurring households across forecast origins and does not establish external validity or causal relationships. Recorded sales at the observed retailer are not total household consumption or profit. High local explanation fidelity does not establish predictive accuracy.

## Citation and data use

For the associated research preprint, cite:

Ganichev, A., Momin, H. A., Poghosyan, A., & Wiragusti, P. (2026). *The Anatomy of Future Revenue: Adaptive Machine Learning for Household Spending Prediction*. Zenodo. https://doi.org/10.5281/zenodo.25157984

See `CITATION.cff` for machine-readable citation metadata. Source data: [The Complete Journey, version 1](https://doi.org/10.17632/7myy93ym6k.1). The repository excludes raw data and individual-level outputs. No additional permission to redistribute the source dataset is asserted. Any code license provided in this repository applies to the original code only, not the source dataset or third-party materials.
