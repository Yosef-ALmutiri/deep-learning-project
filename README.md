# Football Player Position Classification ⚽

Classifying football players' primary position (GK / DF / MF / FW) from their per-90 match statistics, using a Random Forest and a Neural Network (MLP).

> CS432 Artificial Intelligence — Course Project

## Overview
Given a player's season statistics, can a machine learning model predict the player's primary position? This project answers that question using real match data from the top five European leagues (2024–2025), with every statistic normalized per 90 minutes. Such a model can help coaches and data analysts, for example by finding an emergency replacement whose statistics fit a more defensive or attacking role, or by highlighting players whose playing style is close to another position.

## Dataset
- **Source:** [Football Players Stats (2024-2025)](https://www.kaggle.com/datasets/hubertsidorowicz/football-players-stats-2024-2025) on Kaggle (MIT license)
- **Season:** 2024–2025, Big 5 European leagues (2,854 rows, 267 columns)
- **After cleaning:** 1,556 players (duplicates removed, at least 900 minutes played)
- The data is **not included** in this repository. Download it and place the CSV file in `data/raw/big5_2024/`.

## Project Structure
```
deep-learning-project/
├── notebooks/
│   ├── 01_data_exploration.ipynb   # first look at the raw data
│   ├── 02_cleaning.ipynb           # duplicates, 900-minute filter, target, leakage removal
│   ├── 03_visualization.ipynb      # tackles, clearances and shots by position
│   ├── 04_features.ipynb           # 24 statistics converted to per-90 values
│   └── 05_models.ipynb             # baseline, Random Forest, MLP, cross-validation, final test
├── images/                         # saved figures
├── LEARNING.md                     # my learning log (in Arabic)
└── requirements.txt
```

## Results
| Model | CV Macro F1 (5-fold) | Test Accuracy | Test Macro F1 |
|---|---|---|---|
| Random Forest | 0.908 ± 0.014 | 0.86 | 0.88 |
| MLP (Neural Network) | 0.897 ± 0.012 | 0.88 | 0.90 |

Baseline (always predicting the most common class, DF): 39% validation accuracy.

The results are reproducible: running all notebooks on two different computers (Windows and Linux) gave identical numbers.

![Confusion matrix of the Random Forest on the test set](images/confusion_rf_test.png)

![Top 10 most important features](images/feature_importance.png)

## Key Findings
- **Clearances are the strongest clue.** Clearances per 90 is the most important feature (0.18), followed by touches in the player's own penalty area, shots, and touches in the opponent's penalty area.
- **The errors are logical.** 28 of the 32 test errors were between neighboring positions (DF↔MF or MF↔FW), and no goalkeeper was misclassified. On the validation set, 19 of the 28 errors were players registered in two positions, and in all 19 the model predicted their second position.
- **The two models are tied.** The Random Forest scored slightly higher in cross-validation, and the MLP scored slightly higher on the test set (0.90 vs 0.88 macro F1). The Random Forest was chosen because it is easier to interpret and does not need feature scaling.

## How to Run
```bash
git clone https://github.com/Yosef-ALmutiri/deep-learning-project.git
cd deep-learning-project
python -m venv .venv
.venv\Scripts\activate          # Windows (Mac/Linux: source .venv/bin/activate)
pip install -r requirements.txt
```
Then run the notebooks in order, from `01` to `05`.

## Ethics
The dataset contains only public match statistics of professional players. Player names and clubs are used only to identify players in the error analysis, not as model inputs.

## Tools
Python 3.14 · pandas · scikit-learn · matplotlib · seaborn · Jupyter

## AI Assistance
Claude (Anthropic) was used as a learning and language assistant: it explained concepts and helped with translation. All code was written by the author, and all analysis and results were verified by the author. No pre-trained machine learning models were used in the project. (see `LEARNING.md`).


## Author
[Yosef-ALmutiri](https://github.com/Yosef-ALmutiri)
