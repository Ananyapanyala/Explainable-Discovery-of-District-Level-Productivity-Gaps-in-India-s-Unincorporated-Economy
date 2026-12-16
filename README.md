# Explainable Discovery of District-Level Productivity Gaps in India's Unincorporated Economy

This project uses establishment-level survey data to examine productivity and economic differences across India's unincorporated economy. The notebook audits and maps survey district codes to the official ASUSE district reference, explores state and industry patterns, evaluates productivity and high-GVA prediction models, and explains model predictions with SHAP and permutation importance.

## Notebook

[Open the analysis in Google Colab](https://colab.research.google.com/github/Ananyapanyala/Explainable-Discovery-of-District-Level-Productivity-Gaps-in-India-s-Unincorporated-Economy/blob/main/Explainable_Discovery_of_District_Level_Productivity_Gaps_in_India's_Unincorporated_Economy.ipynb)

The notebook is designed to run from top to bottom in Google Colab. It covers:

- Data checks, outlier flags, and construction of an official district-code crosswalk.
- State- and industry-level GVA and GVA-per-worker profiles.
- Statistical comparisons and regression models, including industry effects and digital-adoption variables.
- Regression and high-GVA classification model evaluation and tuning.
- SHAP and permutation-based feature-importance analysis.

## Data

The source data files are not included in this repository. Before running the notebook:

1. Provide `ML_EXPORT_V2.csv` when prompted. The notebook expects an establishment-level export with columns such as `NSSREG`, `DIST`, `GVA_VALUE`, `GVA_PER_WORKER`, `TOTAL_WORKERS`, and the establishment-characteristic fields used in the analysis. The saved notebook output shows 687,884 rows and 33 columns.
2. Provide `ASUSE_2025_Vol_I.pdf` when prompted so the notebook can extract and verify the official district reference in Appendix II.
3. The notebook downloads the official NIC-2008 classification workbook from the Ministry of Statistics and Programme Implementation (MoSPI), so an internet connection is needed for that step.

The crosswalk output in the saved run contains 778 survey district-code combinations: 774 are marked as officially verified and four remain pending. Review those unresolved codes before interpreting district-level results.

## Running the analysis

1. Open the notebook using the Colab link above.
2. Upload the required CSV and PDF when requested.
3. Run the cells in order. Several modeling sections install packages in the notebook, including PyMuPDF, CatBoost, LightGBM, Optuna, and SHAP.

The analysis also uses common Python data-science libraries, including pandas, NumPy, SciPy, statsmodels, scikit-learn, and Matplotlib.

## Example saved-run results

The notebook's saved outputs report the following metrics for its final independent test set:

| Model | Metric | Result |
| --- | --- | ---: |
| Tuned LightGBM high-GVA classifier | Accuracy | 0.8749 |
| Tuned LightGBM high-GVA classifier | ROC-AUC | 0.9222 |
| Tuned LightGBM high-GVA classifier | PR-AUC | 0.8438 |

These are outputs from the saved notebook run, not guaranteed results for other input data or library versions. The notebook defines `high GVA` using the 75th-percentile GVA threshold calculated on its training split.
