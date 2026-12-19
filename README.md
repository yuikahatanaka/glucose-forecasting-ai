# Blood Glucose Forecasting & Hypoglycaemia Early Warning

MSc Applied Artificial Intelligence | London South Bank University | 2026

## Overview
Multi-task deep learning for 30- and 60-minute glucose forecasting and hypoglycaemia early warning from continuous glucose monitoring data. The notebook compares statistical baselines, gradient boosting, LSTM and attention-based BGformer models using patient-wise cross-validation.

## Reported results
| Model | RMSE 30 | RMSE 60 | Average precision | ROC-AUC |
|---|---:|---:|---:|---:|
| Trivial baseline | 17.9930 | 29.5996 | 0.4815 | 0.9009 |
| CGM + Events HGB | 14.1268 | 24.7271 | 0.6042 | 0.9377 |
| LSTM | 13.9975 | 25.2305 | 0.3701 | 0.8355 |
| BGformerLight | 14.0013 | 24.7378 | 0.6113 | 0.9363 |
| BGformerDual | 14.1751 | 24.7929 | 0.6629 | 0.9539 |

BGformerDual achieved the highest average precision and ROC-AUC in the reported comparison, but not the lowest forecasting error. The notebook also includes ablation, bootstrap and failure analyses.

## Setup
Install dependencies with `pip install -r requirements.txt`, then open `project.ipynb` in Jupyter. The original coursework helper `cw_kit` must be obtained separately and placed in `private/cgm_tools/`; authorised development data must be placed in `private/development_set/`. Neither is distributed here. Hidden assessment queries and submission/export cells were removed. The notebook is not independently reproducible without these prerequisites. Dependency versions are not pinned or verified.

## Limitations
Academic prototype only; not clinically validated or suitable for medical decisions. Results are from the original notebook, not a new execution. Do not publish patient-level data, predictions or coursework materials without permission.
