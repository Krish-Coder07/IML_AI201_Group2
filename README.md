# Breast Cancer Diagnosis with the Wisconsin Diagnostic Dataset

This project compares a NumPy logistic regression baseline with RBF-SVM and XGBoost on the Wisconsin Diagnostic Breast Cancer (WDBC) dataset. It studies which features help distinguish malignant from benign cases and how decision thresholds trade missed malignancies against false alarms.

**AI201 · IIIT Delhi**

Team: Nikhil Kumar Karn (2025338), Yaman Kumar (2025561), Krish Gupta (2025269), Harshit Singh (2025224)

## Notebook

[AI_Project(Post Midsem).ipynb.ipynb](AI_Project%28Post%20Midsem%29.ipynb.ipynb) contains both parts in execution order. The standalone [midsem notebook](AI_Project%28Before%20Midsem%29.ipynb) is also available.

- **Midsem:** Exploratory data analysis, stratified splitting, logistic regression from scratch, repeated cross-validation and cost-based threshold selection.
- **Endsem:** Feature-group and in-fold feature-selection experiments, nested cross-validation, probability calibration, review flagging, simulated measurement noise and final hold-out evaluation.

The dataset contains 569 records and 30 input features after dropping the ID and empty column. The split uses 397 fit, 84 validation and 88 hold-out cases. Endsem development uses the combined 481 fit and validation cases. See the [UCI Wisconsin Diagnostic Breast Cancer dataset](https://doi.org/10.24432/C5DW2B).

## Run locally

Use **Python 3.12**. Keep the notebook and the project's [`data.csv`](data.csv) in the same directory, then run these commands from that directory.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

On Windows PowerShell, use `py -3.12 -m venv .venv` and `.\.venv\Scripts\Activate.ps1` for the first two steps.

Open the notebook, select the Python kernel from `.venv`, and run all cells from the top. The notebook's setup cell requests the same pinned scikit-learn and XGBoost versions as `requirements.txt`. See [Reproducibility](REPRODUCIBILITY.md) for the CSV checksum, command-line execution and expected outputs.

## Selected results

| Model | Mean nested CV AUC | Mean nested CV cost per outer fold |
| --- | ---: | ---: |
| Logistic regression | 0.9916 | 12.3 |
| RBF-SVM | 0.9934 | 10.1 |
| XGBoost | 0.9916 | 9.8 |

Cost is `5 × false negatives + false positives`. Logistic regression gets preference when it is within one mean cost unit of the lowest-cost model. This rule selected XGBoost, using 150 trees, depth 2 and a learning rate of 0.1.

| Model on the 88-case hold-out | Cutoff | Recall | Specificity | ROC AUC | FN | FP |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Selected XGBoost | 0.18 | 1.0000 | 0.9818 | 0.9994 | 0 | 1 |
| Midsem logistic regression reference | 0.25 | 1.0000 | 1.0000 | 1.0000 | 0 | 0 |

The hold-out contains 33 malignant cases. XGBoost's 95% exact recall interval was **0.8942 to 1.0000**. The cost ratio and review limit are experimental assumptions, and the review experiment measures flagged cases. Performance on independently collected clinical data remains untested.
