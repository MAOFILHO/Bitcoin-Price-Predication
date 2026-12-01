# Bitcoin Price Prediction

Bitcoin price prediction has garnered significant attention due to its volatile nature and the potential for lucrative trading opportunities. With the rise of **Machine Learning (ML)**, predicting market trends has become increasingly feasible. This project explores how ML can be utilized to predict Bitcoin's price movement, specifically whether a trade will result in a profitable outcome. By leveraging various ML models, such as **Logistic Regression**, **Support Vector Machines (SVM)**, and **XGBoost**, we aim to analyze Bitcoin price data to forecast future trends.

We begin by loading and exploring Bitcoin price data, focusing on OHLC (Open, High, Low, Close) values from 2014 to 2022. Next, we perform feature engineering, introducing variables such as \"open-close\" and \"low-high\" to better understand market behaviour. With preprocessed data, we train multiple ML models to predict the market's direction. The model's performance is evaluated using metrics like ROC-AUC, offering insights into the effectiveness of different algorithms in predicting Bitcoin price movements.

## Models
| Model | Notes |
|---|---|
| Logistic Regression | Balanced; best generalisation |
| SVM (poly kernel) | Moderate overfitting |
| XGBoost | Highest train AUC; prone to overfit |

**Evaluation metric:** ROC-AUC (soft probabilities)



## Project Structure

```
bitcoin_price_prediction/
├── data/
│   └── bitcoin.csv          # Raw OHLC dataset
├── outputs/                 # Generated charts + model_results.csv
├── screenshots/             # Images shown in this README
├── main.py                  # Full pipeline (EDA → FE → train → evaluate)
├── requirements.txt
└── README.md
```



## Quick Start

### 1. Python version
Python **3.10+** required.

### 2. Create & activate a virtual environment
```bash
python3.11 -m venv .venv
source .venv/bin/activate      # macOS / Linux
# .venv\Scripts\activate       # Windows
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the pipeline
```bash
python main.py
```

All plots and the model results CSV are written to `./outputs/`.



## Outputs

| File | Description |
|---|---|
| `01_close_price.png` | Bitcoin close price over time |
| `02_distributions.png` | OHLC distribution histograms |
| `03_boxplots.png` | OHLC boxplots |
| `04_yearly_averages.png` | Yearly mean OHLC bar charts |
| `05_target_distribution.png` | Up/Down class balance pie chart |
| `06_correlation_heatmap.png` | High-correlation feature heatmap |
| `07_confusion_matrix.png` | Confusion matrix (Logistic Regression) |
| `model_results.csv` | Train & val ROC-AUC for all 3 models |



## Feature Engineering

| Feature | Description |
|---|---|
| `open-close` | Open − Close (daily momentum) |
| `low-high` | Low − High (daily range, always ≤ 0) |
| `is_quarter_end` | 1 if month ∈ {3, 6, 9, 12} |
| `target` | 1 if next-day Close > today's Close |



## Notes
- Train/validation split is **chronological** (70 % / 30 %) to avoid data leakage.
- `Adj Close` is dropped because it is identical to `Close` in this dataset.
- Model accuracy is close to 50 % — consistent with the efficient-market hypothesis for short-horizon crypto prediction with minimal features.



## Screenshots

Captured from a run of `python main.py`. The images are stored in [`screenshots/`](screenshots/).

### Bitcoin close price
![Bitcoin close price](screenshots/01_close_price.png)

### OHLC distributions
![OHLC distributions](screenshots/02_distributions.png)

### OHLC boxplots
![OHLC boxplots](screenshots/03_boxplots.png)

### Yearly averages
![Yearly averages](screenshots/04_yearly_averages.png)

### Target class distribution
<img src="screenshots/05_target_distribution.png" alt="Target class distribution" width="450" />

### High-correlation heatmap
<img src="screenshots/06_correlation_heatmap.png" alt="High-correlation heatmap" width="600" />

### Confusion matrix (Logistic Regression)
<img src="screenshots/07_confusion_matrix.png" alt="Confusion matrix" width="500" />

### Model results (terminal output)
![Model results terminal output](screenshots/08_model_results_terminal.png)

## Author

**Marcos Oliveira** — [LinkedIn](https://www.linkedin.com/in/mfilho1/) | [GitHub](https://github.com/MAOFILHO)
