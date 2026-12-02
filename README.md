# Machine Learning Practice

Class notebooks, assignments and datasets from my machine learning coursework, written in Python with Jupyter. The work covers NumPy, pandas and matplotlib basics, data preprocessing, and supervised and unsupervised models in scikit-learn.

## Repository layout

```
ML/
├── Assignments/
│   └── NumPy_Practice_Notebook.ipynb
├── Datasets/                 # CSV files used by the notebooks
├── notebooks/                # class and practice notebooks
│   ├── numpy.ipynb
│   ├── pandas.ipynb
│   ├── pandas_basics.ipynb
│   ├── pandas_revision.ipynb
│   ├── matplotlib.ipynb
│   ├── preprocessing_demo.ipynb
│   ├── logistic_placement.ipynb
│   ├── loan_practice.ipynb
│   ├── scikit.ipynb
│   ├── CV_and_ROC_AUC.ipynb
│   ├── unsupervised.ipynb
│   ├── Sep15.ipynb
│   └── Sep16.ipynb
└── README.md
```

Most notebooks read data from `../Datasets/`, so keep `notebooks/` and `Datasets/` side by side.

## Notebooks

### Assignments

| Notebook | What it covers |
| --- | --- |
| `NumPy_Practice_Notebook.ipynb` | 14 NumPy questions built around a class mark sheet: building arrays, templates and sequences, filtering and shortlisting, revaluation updates, summaries, subject-wise and student-wise reports, grace marks and weightage, merging records, and cleaning and grading. |

### notebooks/

| Notebook | What it covers |
| --- | --- |
| `numpy.ipynb` | NumPy installation, arrays and a practice question set. |
| `pandas.ipynb`, `pandas_basics.ipynb` | pandas basics. |
| `pandas_revision.ipynb` | pandas revision with practice: first look, selecting, filtering and sorting. |
| `matplotlib.ipynb` | Plotting with matplotlib and seaborn. |
| `preprocessing_demo.ipynb` | Step-by-step preprocessing on `placement.csv`: separating numeric and categorical columns, handling missing values, encoding, scaling, combining steps with `ColumnTransformer`, then train/test split, model fit, predictions and evaluation. |
| `logistic_placement.ipynb` | Logistic regression for placement prediction: definition, formulas and sigmoid, then load, clean, split, scale, train, predict and check accuracy. |
| `loan_practice.ipynb` | Practice exercise on loan approval: the same pipeline as above plus a confusion matrix and how to read it. |
| `CV_and_ROC_AUC.ipynb` | Cross-validation (the single-split problem, K-Fold, `cross_val_score`) and ROC and AUC theory with a worked 10-student example, practice, a quiz and solutions. |
| `scikit.ipynb` | scikit-learn practice using pandas, matplotlib and seaborn. |
| `unsupervised.ipynb` | Unsupervised learning notebook using scikit-learn, SciPy, matplotlib and seaborn. |
| `Sep15.ipynb`, `Sep16.ipynb` | Class notebooks from 15 and 16 September using NumPy, pandas, matplotlib, seaborn and scikit-learn. |

## Datasets

`Titanic.csv`, `bike_resale.csv`, `bookings.csv`, `food_orders.csv`, `loan_approval.csv`, `loan_approval 2.csv`, `mpg.csv`, `placement.csv`, `placement .csv`, `planets.csv`, `report.csv`, `smoker_summary.csv`, `spotify_dataset.csv`, `tested.csv`, `tip.csv`

## Tools

Python, Jupyter Notebook, NumPy, pandas, matplotlib, seaborn, scikit-learn, SciPy.

## Running the notebooks

```bash
git clone https://github.com/Sirwagya/ML.git
cd ML
pip install numpy pandas matplotlib seaborn scikit-learn scipy jupyter
jupyter notebook
```
