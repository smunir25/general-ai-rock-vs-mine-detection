# Rock vs Mine Detection

A binary classification machine learning project that predicts whether an underwater object is a **Rock** or a **Mine** based on sonar signal data. Built using Logistic Regression trained on the SONAR dataset.

## Features

- Binary classification using sonar frequency response features
- Logistic Regression model with train and test accuracy evaluation
- End-to-end notebook covering data loading, EDA, model training, and prediction
- Interactive prediction using a sample input vector

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core language |
| Scikit-learn | Logistic Regression & evaluation |
| Pandas / NumPy | Data manipulation |
| Matplotlib / Seaborn | Exploratory data visualization |

## Project Structure

```
rock-vs-mine-detection/
├── Rock vs Mine Prediction.ipynb   # Full ML notebook
└── LICENSE
```

## Getting Started

### Prerequisites

- Python 3.7+
- Jupyter Notebook

### Installation

```bash
git clone https://github.com/smunir25/general-ai-rock-vs-mine-detection.git
cd general-ai-rock-vs-mine-detection
pip install numpy pandas matplotlib seaborn scikit-learn notebook
```

### Run

```bash
jupyter notebook "Rock  vs Mine Prediction.ipynb"
```

## Dataset

The **SONAR dataset** contains 208 samples with 60 numerical features representing sonar signal frequencies bounced off underwater objects.

| Column | Description |
|--------|-------------|
| Features (0–59) | Sonar signal energy in different frequency bands |
| Label | `R` = Rock, `M` = Mine |

## Model

- **Algorithm:** Logistic Regression
- **Features:** 60 sonar frequency response values
- **Output:** `Rock` or `Mine`

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
