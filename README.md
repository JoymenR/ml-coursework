# Machine learning and Python coursework

These are the shorter assignments from my B.Tech in Software Engineering (UCAM, BDSE programme), October 2023 to April 2024. They cover Applied Machine Learning (supervised models, evaluation, tuning) and Python Programming for AI (NumPy, pandas, Matplotlib, Seaborn).

Each folder holds the notebook and its data, and every notebook is saved with its outputs, so you can read the results on GitHub.

## Applied Machine Learning

| # | Notebook | What it covers | Result |
|---|---|---|---|
| 1 | [Titanic survival](applied-ml/01-titanic-survival/titanic_survival.ipynb) | Data assessment, cleaning, feature engineering, scaling and **logistic regression** | **83.6% accuracy, AUC 0.90** |
| 2 | [Used car prices](applied-ml/02-used-car-prices/used_car_prices.ipynb) | Exploration, encoding, missing values and **linear regression** | R² 0.48, a baseline to improve on |
| 3 | [Model tuning](applied-ml/03-model-tuning/model_tuning.ipynb) | **Random Forest vs SVR vs KNN** regression with cross-validation, then **GridSearchCV** and **RandomizedSearchCV** | Random Forest best: MSE 18.0 down to **16.9** after tuning (SVR 80.6, KNN 81.2) |
| 4 | [Gender classification with trees](applied-ml/04-gender-classification-trees/gender_classification_trees.ipynb) | **Decision Tree and Random Forest** on facial measurements, with cross-validation | Random Forest **97.8%** accuracy, 97.9% precision and recall |
| 5 | [Neural network vs SVC](applied-ml/05-ann-vs-svc/ann_vs_svc.ipynb) | **MLP neural network vs Support Vector Classifier**, tuned with grid search, on the same task | SVC 97.4%, neural network 97.2% |

## Python Programming for AI

| # | Notebook | What it covers |
|---|---|---|
| 7 | [NumPy and Matplotlib](python-for-ai/07-numpy-and-matplotlib/numpy_and_matplotlib.ipynb) | My notes and exercises on arrays, vector maths and plotting |
| 8 | [Sales data visualisation](python-for-ai/08-sales-data-visualisation/sales_data_visualisation.ipynb) | Monthly sales of six products: total profit, cumulative units and profit, and per-product trends |
| 10 | [Crime and corruption in India, 2020](python-for-ai/10-crime-and-corruption-2020/crime_and_corruption_2020.ipynb) | State-wise crime and corruption-case tables in pandas: histograms, correlation heatmaps, and state-wise total, charge-sheeted and pending cases |

## What these taught me

- **The supervised-learning workflow** end to end: explore, clean, engineer features, scale, split, train, evaluate and conclude.
- **Choosing metrics:**
  - accuracy, precision, recall and AUC for classification
  - R² and MSE for regression
  - looking past a single number
- **Comparing models fairly:** use cross-validation, and keep everything the same except the model.
- **Hyper-parameter tuning:** grid search vs randomised search, and when each is worth the compute.
- **Data analysis basics:** pandas for wrangling, and Matplotlib and Seaborn for turning a table into a chart someone can read.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook
```

Each notebook reads the CSV in its own folder. They were written on Windows and Google Colab, so a few cells may still point at their original file paths.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, SciPy, scikit-learn, Jupyter.

The datasets were provided with the coursework: the Titanic passenger list, a used-car price table, a gender-classification table of facial measurements, a product sales table, and India's 2020 crime and corruption statistics.
