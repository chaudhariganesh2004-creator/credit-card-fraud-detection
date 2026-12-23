# Credit card fraud detection

Compare Isolation Forest with a Keras autoencoder for detecting unusual card transactions on the ULB benchmark.

[View notebook](credit-card-fraud-detection.ipynb) · [Open in Google Colab](https://colab.research.google.com/github/chaudhariganesh2004-creator/credit-card-fraud-detection/blob/main/credit-card-fraud-detection.ipynb)

## Data and evaluation

The notebook downloads the [ULB card transaction dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) with [OpenML](https://www.openml.org/d/1597) as a fallback. It uses a stratified 70/30 split and fits the scaler on training data only.

| Model | How it flags a transaction |
| --- | --- |
| Isolation Forest | Uses 100 trees and an assumed anomaly fraction of 0.2%. |
| Keras autoencoder | Learns to reconstruct genuine transactions and flags errors above the 99.5th percentile on genuine validation records. |

Compare precision and recall together to see the trade-off between missed cases and false alerts. The last cell writes `fraud_model_comparison.csv` and `fraud_test_predictions.csv`. Use a TensorFlow-compatible environment for local runs.

## Get started

Open the notebook in Colab with internet access and run the cells in order. For a local run, use a fresh Python environment.

```bash
git clone https://github.com/chaudhariganesh2004-creator/credit-card-fraud-detection.git
cd credit-card-fraud-detection
python -m pip install -r requirements.txt
python -m jupyterlab credit-card-fraud-detection.ipynb
```

---

MBA FinTech · GTU FT 11 · Educational exercise
