# NetGuard AI

NetGuard AI is a Deep Learning in Cybersecurity project by Arnur Kabdigali and Aruzhan Kulmukhanova (CS-2409). We study how well network intrusion detectors recognize attacks that were absent from training.

## Assignment 1

We compared logistic regression, gradient-boosted trees and a multilayer perceptron (MLP) on [CIC-IDS2017](https://www.unb.ca/cic/datasets/ids-2017.html). Open any notebook to view the saved results without running the code.

| Notebook | What it covers |
| --- | --- |
| [Part A — Data preparation](notebooks/Assignment1_PartA.ipynb) | Checks the two dataset exports, removes overlap between splits and prepares 68 features. |
| [Part B — Baselines](notebooks/Assignment1_PartB.ipynb) | Tunes logistic regression and HistGradientBoosting and selects a threshold for each model. |
| [Part C — Neural network](notebooks/Assignment1_PartC.ipynb) | Trains a PyTorch MLP with weighted loss and early stopping. |
| [Part D — Evaluation](notebooks/Assignment1_PartD.ipynb) | Compares three MLP seeds with the baselines, tests a shift in two flow rates and examines individual errors. |

### Test results

We split whole capture files into 1,089,858 training flows, 233,541 validation flows and 233,541 test flows. The Tuesday test capture contained 12,497 attacks (5.35%). Both attack types, FTP-Patator and SSH-Patator, were absent from training.

| Model | Average precision | Precision | Recall | False positive rate |
| --- | ---: | ---: | ---: | ---: |
| Logistic regression | 0.12553 | 6.87% | 29.23% | 22.41% |
| HistGradientBoosting | 0.06671 | 5.44% | 41.12% | 40.39% |
| MLP (mean of three seeds) | 0.21973 | 9.09% | 29.24% | 16.54% |

We selected each threshold by maximizing validation F1. Average precision measures how well the model ranks attacks across thresholds. The other columns use the selected cutoffs.

The MLP ranked attacks best and raised about 12,972 fewer false alarms than logistic regression at similar recall. Its overall recall hides a large gap between the two attack types. Each MLP run detected roughly half of the FTP attacks but only 24 of 5,345 SSH attacks.

### Reproduce the experiment

1. Use Jupyter or VS Code with a Python environment containing NumPy, pandas, scikit-learn, joblib, PyTorch, Matplotlib and IPython.
2. Place `GeneratedLabelledFlows.zip`, `MachineLearningCSV(1).zip`, `GeneratedLabelledFlows.md5` and `MachineLearningCSV.md5` in your Downloads folder or beside the notebooks. Part A expects these exact filenames. Keep both archives compressed.
3. Use `notebooks/` as the working directory. Run Part A once to create `study_cache/X.npy` and `study_cache/rows.npz`. Run Parts B and C with those same files to save the models and thresholds.
4. Run Part D to evaluate the models and export a new results archive. Keep datasets, caches, model files and generated archives local.

The displayed Part D outputs were restored from the team's saved results archive. Section 9 optionally checks an existing `Part_D_results.zip` without training. To run that section alone, put the archive beside the notebook.

## Next steps

We plan to compare the supervised MLP with an autoencoder and Isolation Forest trained on benign traffic. For that comparison, we will choose thresholds at a common validation false positive rate and report recall for each attack type. A planned Django dashboard will let reviewers inspect flow scores, thresholds and alerts.

## Acknowledgments

We used AI assistance for code, documentation and checks of the exported results. The notebooks describe its use in each part.
