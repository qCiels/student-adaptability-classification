# Student Adaptability Classification

An Artificial Intelligence course project that compares supervised-learning models for classifying students' adaptability to online education as **High**, **Low**, or **Moderate**.

The analysis evaluates logistic regression, decision trees, support vector machines, and XGBoost. It uses leakage-safe preprocessing, group-aware validation, hyperparameter tuning, and a final untouched holdout set.

## Results

The selected SVC model achieved the following results on a 241-row holdout set:

| Metric | Score |
| --- | ---: |
| Accuracy | 0.651 |
| Macro F1 | 0.448 |
| Macro one-vs-rest ROC AUC | 0.733 |

Grouped 10-fold cross-validation selected SVC with a mean macro F1 of **0.487**. Class duration, financial condition, and age had the highest training-only mutual-information scores.

The minority **High** class was not recovered in the final holdout predictions. This is reported directly rather than hidden by the overall accuracy; it shows that the model is not ready for real-world decision-making and that more representative data or imbalance-aware modeling is needed.

## Methodology

The public version improves the original course analysis in four ways:

- Categorical encoding is fitted inside each model pipeline, preventing validation information from entering preprocessing.
- All 1,205 survey rows are retained. The data has no respondent identifier, so identical answer combinations do not prove that records are duplicates.
- Identical feature profiles remain in the same fold through `StratifiedGroupKFold`, preventing the same profile from appearing in both training and validation data.
- Models are selected with grouped cross-validation on the training partition, followed by one evaluation on the holdout set.

The notebook also includes class-distribution analysis, training-only mutual information, a comparison of 12 model configurations, hyperparameter searches, a classification report, a confusion matrix, and one-vs-rest ROC curves.

## Repository structure

```text
.
├── data/
│   └── students_adaptability_level_online_education.csv
├── DATA_LICENSE.md
├── README.md
├── requirements.txt
└── student_adaptability_classification.ipynb
```

## Run locally

Python 3.11 or newer is recommended.

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

Or on macOS/Linux:

```bash
source .venv/bin/activate
```

Install the dependencies, then open `student_adaptability_classification.ipynb` in VS Code or another Jupyter-compatible editor and run all cells from the repository root.

```bash
python -m pip install -r requirements.txt
```

The committed notebook already contains the reproducible outputs from a complete run.

## Dataset

The project uses the [Students Adaptability Level in Online Education](https://www.kaggle.com/datasets/mdmahmudulhasansuzan/students-adaptability-level-in-online-education) dataset. It contains 1,205 observations, 13 categorical input features, and one target column.

Dataset attribution, the original paper, and CC BY-SA 4.0 terms are documented in [DATA_LICENSE.md](DATA_LICENSE.md).

## Contributors

- **Omar Al-Shalabi** — led model training and comparison; contributed jointly to data preparation, analysis, hyperparameter tuning, and evaluation.
- **[Mustabir Islam](https://github.com/Muhit2004)** — contributed jointly to data preparation, analysis, hyperparameter tuning, and evaluation.

This repository is a revised, reproducible presentation of the original team coursework. Student identification numbers have been removed.

## Limitations

- The target classes are imbalanced, with only 100 observations in the High class.
- The features are coarse, self-reported categorical survey responses.
- Results describe associations and do not establish causation.
- Performance may not generalize to students or learning environments outside the source dataset.

## Licensing

The dataset is redistributed under CC BY-SA 4.0; see [DATA_LICENSE.md](DATA_LICENSE.md). No separate license is currently granted for the project code or notebook content.
