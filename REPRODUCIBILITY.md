# Reproducing the notebook

## Environment and input

Use Python 3.12 and the direct dependencies pinned in [requirements.txt](requirements.txt). The final notebook expects **XGBoost 3.2.0** and **scikit-learn 1.8.0**. Different XGBoost versions can shift the selected cutoff and hold-out scores. The numerical results were checked on Linux with Python 3.12 and these model package versions preinstalled.

Use the project's [`data.csv`](data.csv) in its original row order. It has 569 data rows, 32 named columns and a trailing empty column. The notebook removes `id` and `Unnamed: 32` and maps `M` to 1 and `B` to 0. Feature names such as `radius_mean` and `concave points_worst` come from the CSV header. Row order matters because the split is generated from row positions within each class.

Expected SHA-256 for the supplied CSV:

```text
1425d9affa78ba8e53afc81d0ef8a19069ee10c4b21fe89b3cf514071b12ee33
```

Check it with `sha256sum data.csv` on Linux, `shasum -a 256 data.csv` on macOS, or `Get-FileHash data.csv -Algorithm SHA256` in PowerShell. Different line endings can change the hash. Preserve the header and row order.

## Execute and check the outputs

Follow the environment setup in the [README](README.md). With the environment active, run all cells in JupyterLab, or execute a separate notebook copy from the directory containing the notebook and `data.csv`.

```bash
jupyter nbconvert --to notebook --execute --ExecutePreprocessor.timeout=600 --output reproduced.ipynb "AI_Project(Post Midsem).ipynb.ipynb"
```

The command saves the executed copy as `reproduced.ipynb`. The first version check should print `3.2.0 1.8.0`, in XGBoost then scikit-learn order. Nested cross-validation is the longest step.

For Google Colab, open the notebook and upload `data.csv` to the runtime's working directory. Run the package installation cell before starting the experiments. If Colab has already imported a different version of scikit-learn or XGBoost, restart the runtime after installation and run the notebook from the top.

| Notebook section | Expected output |
| --- | --- |
| Data preparation | 397 fit, 84 validation, 88 hold-out cases |
| Repeated baseline CV | Mean recall 0.940 and AUC 0.992 at cutoff 0.50 |
| Midsem out-of-fold threshold | 0.25 for the 5:1 cost ratio |
| Feature selection | 0.90 correlation filter retains 20.6 features on average, AUC about 0.991 |
| Nested comparison | Mean costs 12.3 for LR, 10.1 for RBF-SVM and 9.8 for XGBoost |
| Calibration and cutoff | Raw XGBoost scores, final cutoff 0.18 |
| Review flagging | Margin 2 log-odds units, 9.67% of development cases flagged |
| Final hold-out | XGBoost has 0 FN, 1 FP and ROC AUC 0.9994 at cutoff 0.18 |
| Hold-out review | 10 of 88 cases flagged, including the sole XGBoost false positive |

## How the split and tuning work

- **Initial split:** Seed 42, stratified by diagnosis. The 481-case development pool combines fit and validation. The 88-case hold-out is scored after fixing the final settings.
- **Baseline and feature experiments:** Stratified 5-fold CV over seeds 42, 43 and 44. Scaling and data-driven feature selection are fitted using the training rows of each split.
- **Nested model comparison:** Five outer folds for each of seeds 42 and 43. Three inner folds choose model settings by log loss and a cutoff by `5 × FN + FP`. The outer fold measures performance. The selected model's most frequently chosen configuration is used for final refitting.
- **Final cutoff and review margin:** Development out-of-fold predictions determine the cutoff and the widest tested log-odds band within a 15% review workload limit. The hold-out is scored at the resulting cutoff and margin after refitting on the full development pool.
- **Randomized checks:** RBF-SVM and XGBoost use `random_state=0`; XGBoost uses one worker. The noise test uses seed 42. The hold-out AUC interval uses 2,000 stratified bootstrap draws with seed 0.

## Detailed midsem checks

These checks also apply to the standalone midsem notebook. The NumPy baseline starts with zero weights and uses full-batch gradient descent with a 20,000-step limit. Large step sizes in the learning-rate comparison can cause the loss to oscillate or become non-finite.

| Notebook section | Expected output |
|---|---|
| 1.3 Class distribution | Benign 357 (62.74%), Malignant 212 (37.26%) |
| 1.4 Missing values and duplicates | 0 and 0 |
| 3. Split sizes (benign / malignant) | fit 249 / 148, validation 53 / 31, hold-out 55 / 33 |
| 4.0 Tolerance check, iterations | 1e-2: 125, 1e-4: 1949, 1e-6: 4708, 1e-8: 7633 |
| 4.1 Learning rate (lambda = 0.01) | converged for 0.1, 0.5, 1, 1.5, 5 (7374, 1476, 743, 500, 156 iterations); 0.01 and 10 do not converge; final objective 0.099961; selected eta = 0.5 |
| 4.2 L2 strength | best lambda = 0.003, validation BCE 0.080624, weight norm 3.2696; lambda = 0 and 1e-4 do not converge at eta = 0.5 |
| eta = 5 vs eta = 0.5 | at eta = 5, lambda = 0.1 gives BCE 0.9487 (not converged) and lambda = 1 gives NaN; at eta = 0.5 every lambda from 0.001 up converges |
| 4.3 Validation, threshold 0.5 | accuracy 0.9762, confusion matrix [[53, 0], [2, 29]], recall 0.9355, specificity 1.0, precision 1.0, F1 0.9667, AUC 0.9957 |
| 4.4 Best threshold (5 FN + FP) | 0.15 (0 FN, 4 FP) |
| 5. Single 5-fold CV | recall 0.9440, specificity 0.9901, F1 0.9622, AUC 0.9928 |
| 6. Repeated CV (5-fold x 3) | recall 0.9404, specificity 0.9879, F1 0.9586, AUC 0.9918 |
| 6.1 Out-of-fold threshold, 5:1 cost | 0.25 (FN 7.3, FP 15.3; at 0.5 it is FN 10.7, FP 3.7) |
| 6.1 Best threshold by cost ratio | 1:1: 0.60, 2:1: 0.50, 5:1: 0.25, 10:1: 0.05 |
