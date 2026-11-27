# Student Adaptability Classification

An Artificial Intelligence course team project using Python, pandas, scikit-learn, and XGBoost to classify students' adaptability to online education.

The notebook follows our original submission's straightforward structure: prepare the data, explore the features, compare 12 model configurations, and tune each model family. The analysis is written as sequential notebook cells, with a model dictionary, a training loop, and separate grid-search sections.

## What the project does

1. Inspects the dataset for missing values and repeated rows.
2. Removes identical rows and repairs category names that may have been changed by spreadsheet date formatting.
3. Encodes categorical columns and explores the target distribution and feature relevance using mutual information.
4. Drops the same four features excluded in the original analysis and creates a stratified 80/20 train/test split.
5. Trains and compares **12 configurations**: three each of logistic regression, decision trees, support vector machines, and XGBoost.
6. Tunes each model family with `GridSearchCV`, **10-fold stratified cross-validation**, and **macro F1** scoring.
7. Evaluates predictions using classification reports, ROC curves, and a confusion matrix for the tuned decision tree.

## Relationship to the original submission

The [original Colab submission](https://colab.research.google.com/drive/1MbXXoH6ZlViMtoYkDq03tcBWIjHPGrE_?usp=sharing) contains the methods above. Its saved outputs report **251 records after deduplication** and show two target classes.

The CSV included in this repository contains **1,205 rows**, **13 input features**, and three target classes: **High**, **Low**, and **Moderate**. Removing identical rows leaves **256 records**. The original notebook does not explain how its two-class data was prepared, and the exact data used for those saved outputs has not been recovered.

This version preserves the original analysis structure and uses the included CSV without merging or removing target classes. Small changes make it runnable: the dataset path points to `data/`, report labels come from the data, ROC curves use one-vs-rest averaging, and logistic regression uses a multiclass-compatible solver where needed. Student identifiers have been removed. The committed outputs are generated from the included CSV, so they differ from the original saved results.

The earlier expanded implementation is preserved in [repository history](https://github.com/qCiels/student-adaptability-classification/tree/b92eee56ee20b5e9fb8e5566d3e15b8216041d7d). The main notebook now follows the coursework approach.

## Results

The included CSV leaves **256 records** after deduplication: **204 training** and **52 test** records. The regenerated results for the tuned models are:

| Tuned model | Mean 10-fold CV macro F1 | Test accuracy | Test macro F1 |
| --- | ---: | ---: | ---: |
| Logistic regression | 0.455 | 0.615 | 0.436 |
| Decision tree | 0.526 | 0.481 | 0.348 |
| SVC | 0.497 | 0.519 | 0.376 |
| XGBoost | 0.531 | 0.558 | 0.399 |

Executed with Python 3.13, pandas 2.3.3, NumPy 2.5.5, scikit-learn 1.7.2, and XGBoost 3.4.1.

The notebook includes the reports for all 12 configurations and all four tuned model families. Scores describe the included dataset and this coursework workflow.

## Run the notebook

Create a virtual environment with Python 3.11 or newer:

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

Or on macOS/Linux:

```bash
source .venv/bin/activate
```

Install the dependencies:

```bash
python -m pip install -r requirements.txt
```

Open `student_adaptability_classification.ipynb` in VS Code or another Jupyter-compatible editor, select the virtual environment as the kernel, and run the cells from top to bottom. Use the repository root as the working directory. Scikit-learn is kept below 1.8 to support the coursework's explicit L1/L2 `penalty` settings.

## Files

```text
.
├── data/
│   └── students_adaptability_level_online_education.csv
├── DATA_LICENSE.md
├── README.md
├── requirements.txt
└── student_adaptability_classification.ipynb
```

## Contributors

- **Omar Al-Shalabi** — led model training and comparison; contributed jointly to data preparation, analysis, hyperparameter tuning, and evaluation.
- **[Mustabir Islam](https://github.com/Muhit2004)** — contributed jointly to data preparation, analysis, hyperparameter tuning, and evaluation.

## Limitations

- Identical survey answers do not necessarily identify duplicate respondents; removing identical rows follows the original coursework assumption.
- Label encoding assigns integers to categories, which can impose an artificial order for some models.
- Feature relevance is calculated before the train/test split, so test-set information influences feature analysis. The feature exclusions also follow the original submission rather than being reselected within cross-validation.
- The same test set is inspected for multiple configurations and tuned models, so these scores are exploratory rather than an independent final performance estimate.
- The classes are imbalanced, the sample after deduplication is small, and the survey results may not generalize to other students or learning environments.

## Dataset and licensing

The data comes from [Students Adaptability Level in Online Education](https://www.kaggle.com/datasets/mdmahmudulhasansuzan/students-adaptability-level-in-online-education). Attribution, the original study, and CC BY-SA 4.0 terms are documented in [DATA_LICENSE.md](DATA_LICENSE.md).

No separate license is currently granted for the project code or notebook content.

