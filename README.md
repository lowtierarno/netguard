# NetGuard AI

**Deep Learning-Based Anomaly Detection in Corporate Network Traffic**

NetGuard AI is a research project for the *Deep Learning in Cybersecurity* course. It studies whether a detector trained on benign network flows can recognize attack types absent from training. A planned Django dashboard will let a reviewer replay held-out traffic and inspect which flows each model flags.

**Project status:** Research design. The dataset audit, model training, evaluation, and dashboard are planned work. There are no measured results or runnable demo yet.

## Research question

At a comparable false-positive rate, how many flows from previously unseen attack types does an autoencoder detect compared with Isolation Forest and a supervised multilayer perceptron (MLP)?

Our hypothesis is that the autoencoder will recover more of those flows than the MLP. The comparison with Isolation Forest tests whether a neural model offers an advantage over a simpler detector trained on the same benign traffic.

## How the detector will work

1. **Read a network flow.** Each input is a CSV row summarizing a network conversation. The models will use numerical traffic statistics. The original attack label and capture day will be retained separately for evaluation.
2. **Score the flow.** Each model will produce its own score. The autoencoder learns to reconstruct benign flows. Its score is the mean squared difference between the input features and their reconstruction. A larger error indicates a flow the model found harder to reconstruct.
3. **Apply a threshold.** Each model will flag flows above its own threshold, chosen on validation traffic at a common false-positive target. An alert is a prediction for review. Unusual benign activity can also trigger one.
4. **Inspect the prediction.** The planned dashboard will accept a CSV upload or replay held-out flows. Reviewers will be able to inspect the score, threshold, and alert decision, then compare predictions with recorded labels where available.

| Model | Training examples | Score used to flag a flow |
| --- | --- | --- |
| Autoencoder | Benign flows | Reconstruction error |
| Isolation Forest | Benign flows | How easily the flow is isolated from training examples |
| Supervised MLP | Labeled benign and attack flows | Predicted attack probability |

## Data and evaluation

The study will use flow records from the Canadian Institute for Cybersecurity. To stage the data locally, place the extracted `MachineLearningCSV` files in `data/raw/` and keep the CSVs out of Git. [CIC-IDS2017 dataset and citation](https://www.unb.ca/cic/datasets/ids-2017.html)

| Proposed partition | Capture days | Purpose |
| --- | --- | --- |
| Training | Monday–Wednesday | Fit preprocessing and train each model on its eligible flows |
| Validation | Thursday | Select model settings and alert thresholds |
| Test | Friday | Evaluate the frozen models and thresholds on later traffic |

Before adopting this split, the team will inspect filenames, label counts, non-finite values, duplicate flows across days, and overlap between attack types. Labels, day markers, filenames, and identifying fields will be excluded from model inputs. An attack type will count as *unseen* only after the audit confirms it is absent from training. Changes in benign traffic between capture days can also affect performance.

The evaluation will report the **observed test false-positive rate** alongside per-attack recall, precision, F1, area under the precision–recall curve, and inference cost. Neural model comparisons will use at least three random seeds and report variation across runs. A bottleneck-size experiment will test how compression affects the autoencoder. Error analysis will examine both missed attacks and benign flows that triggered alerts.

## Next milestone

Audit the proposed split and publish a dataset card with per-day counts, class overlap, and duplicate-handling decisions. Those findings will determine which unseen-attack comparisons the data can support.

## Documentation provenance

This overview was drafted with AI assistance from the project brief and course syllabus. It describes the proposed study and contains no experimental results.
