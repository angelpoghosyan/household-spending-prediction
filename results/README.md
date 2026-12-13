# Verified aggregate results

These files contain aggregate results from the complete integrated Colab execution, independently reproduced computationally in a subsequent raw-data-only Colab run by the research team. Both executions completed all 156 code cells and generated 38 output files. The archived metrics are retained at their original numerical precision.

The tables document original development results, revised three-origin metrics, feature and component ablations, paired bootstrap comparisons, regression diagnostics, interval coverage, spending-quartile performance, gate weights, SHAP attribution summaries and LIME fidelity. `run_environment.json` records the execution environment. `window_feature_verification.csv` contains 144 successful checks against earlier cached features from the integrated run. `reproduction_comparison.csv` is the separate post-run comparison of the two complete Colab executions, including aggregate verification statistics for locally generated household-level outputs; no household records are included. When cached reference inputs are absent, the notebook's optional comparison files are empty by design. The archived cross-run comparison is provided here for verification instead.

All 45 revised model-origin metric rows match to numerical precision; the maximum absolute RMSE and MAE differences are 1.14e-13 USD and 2.84e-14 USD, respectively, with identical R². The 38,643 reconstructed feature rows and extended features match exactly as parsed numerical tables. An earlier archived XGBoost implementation differed; both complete Colab runs yield the reported mean RMSE of 270.72 USD rather than 269.91 USD.

`revised_core_summary.csv` has two header levels (metric and statistic). The reported scores are arithmetic means of the three origin-specific metrics; standard deviations across origins are descriptive, not standard errors. The original A/B/C experiment has a different evaluation design and should not be pooled with the revised comparison.

No household-level prediction tables, explanation sample identifiers, raw transactions or saved notebook outputs are included.
