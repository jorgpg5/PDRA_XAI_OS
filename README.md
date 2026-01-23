# Who's Behind the Wheel Matters: Feature Ranking Consensus for Driver Monitoring

This repository contains the code and data for the paper:

**"Who's Behind the Wheel Matters: Using Feature Ranking Consensus to Evaluate Driver Monitoring Features"**

Submitted in IEEE Open Journal of the Computer Society

## Overview

This study demonstrates how consensus feature ranking across multiple machine learning algorithms can extract robust insights from limited experimental data in driver monitoring research. We analyse 103 takeover events from 33 drivers under systematically manipulated impairment conditions (fatigue, cognitive load, visual distraction).

### Key Findings

- Individual driver characteristics (professional training, experience) consistently outrank gaze-based features for predicting takeover reaction time
- The consensus ranking methodology provides a framework for reliable feature importance evaluation despite sample size constraints
- Results challenge current regulatory approaches that rely primarily on gaze metrics

## Methods

### Machine Learning Models
- **XGBoost** - Regularised gradient boosting
- **CatBoost** - Ordered boosting with categorical feature handling
- **Random Forest** - Ensemble bagging approach

### Explainable AI Techniques
- **SHAP** (SHapley Additive exPlanations)
- **Permutation Feature Importance (PFI)**

## Dataset

The dataset contains 103 takeover events from 33 drivers collected at the University of Leeds Driving Simulator (UoLDS).

### Features

| Category | Features |
|----------|----------|
| Experimental | Event Number |
| Gaze Features | AVR, Gaze Entropy, Total Glance Time (On-Road, Off-Road, Relevant Off-Road), Euclidean/Pitch/Yaw Dispersion |
| Profile Features | Age, Driving Experience, Driver Training, Gender |

### Dependencies

- Python 3.8+
- pandas
- numpy
- scikit-learn
- xgboost
- catboost
- shap
- optuna
- matplotlib

## Usage
```python
# Example: Run the full pipeline
python main.py

# Or run individual components
python train_models.py
python evaluate_features.py
```

## Project Structure
```
├── data/
│   └── takeover_dataset.csv
├── models/
│   ├── xgboost_model.py
│   ├── catboost_model.py
│   └── random_forest_model.py
├── explainability/
│   ├── shap_analysis.py
│   └── permutation_importance.py
├── utils/
│   └── preprocessing.py
├── main.py
├── requirements.txt
└── README.md
```

## Acknowledgements

This work was undertaken under the QUT Industry Chair in Empathic Machines, in collaboration with and co-funded by industry partner Seeing Machines, and by the Engineering and Physical Sciences Research Council (EPSRC) through an Impact Acceleration Account grant (IAA4176).

## License

This project is licensed under the [Creative Commons Attribution 4.0 License](https://creativecommons.org/licenses/by/4.0/).

## Ethics

This study received approval from the university's ethics board (FREC 2023-0487-560).
