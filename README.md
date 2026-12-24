# MLtask1
# Machine Learning Task 1 – Sales Prediction

## Project Overview

This project uses the **Superstore** dataset to prepare data for a machine learning task that aims to predict product **Sales** based on **Quantity** and **Discount**.

The notebook (`ML_task1.ipynb`) demonstrates the initial steps of a machine learning workflow: importing libraries, loading and exploring the dataset, checking data quality, selecting input and target features, and splitting the data into training and testing sets.

## Dataset

- **File:** `Superstore.csv`
- **Records:** 9,994
- **Columns:** 21
- **Target column:** `Sales`
- **Input features:** `Quantity`, `Discount`

The dataset contains order, customer, product, sales, quantity, discount, and profit information.

> Place `Superstore.csv` in the same working environment as the notebook, and update the file path in the loading cell if necessary.

## Technologies and Libraries

- Python
- Pandas
- Scikit-learn

Libraries imported in the notebook:

- `pandas` – data loading and handling
- `train_test_split` – splitting the dataset
- `LinearRegression` – linear regression model (imported in the notebook)
- `mean_absolute_error`, `r2_score` – regression evaluation metrics (imported in the notebook)

## Workflow

1. **Import libraries** – import Pandas and the required Scikit-learn tools.
2. **Load the dataset** – read `Superstore.csv` using Windows-1252 encoding.
3. **Understand the data** – inspect the first and last rows, dataset dimensions, and column data types.
4. **Check data quality** – check for missing values and duplicate rows.
5. **Select features and target**:
   - `X = Quantity, Discount`
   - `y = Sales`
6. **Split the dataset** – use a 75% training split and a 25% testing split with `random_state=42`.

The notebook reports:
- Training set: **7,495 rows**
- Testing set: **2,499 rows**

## How to Run

1. Download or clone this project.
2. Make sure Python is installed.
3. Install the required libraries:

   ```bash
   pip install pandas scikit-learn jupyter
   ```

4. Place `Superstore.csv` in the location referenced by the notebook. If you are running locally, change the current Google Colab path (`/content/Superstore.csv`) to your dataset path.
5. Open and run `ML_task1.ipynb` using Jupyter Notebook, JupyterLab, or Google Colab.

## Current Notebook Status

This notebook currently completes dataset exploration, basic data-quality checks, feature selection, and train/test splitting. Although Linear Regression and evaluation metrics are imported, the notebook does **not yet** fit a model or calculate prediction metrics. Model training and evaluation can be added as the next step.

## Project Structure

```text
.
├── ML_task1.ipynb
├── Superstore.csv
└── README.md
```
