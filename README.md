# Szeged Weather Analysis: Humidity vs. Temperature Relationship

This project is a regression analysis of the relationship between humidity and temperature, using the Szeged, Hungary weather dataset from 2006-2016.

This analysis aims to answer the following key questions:
1.  Is there a relationship between Humidity and Temperature?
2.  Is there a relationship between Humidity and Apparent Temperature?
3.  Can we predict the Apparent Temperature given only the Humidity?

## Data Source

The dataset used in this project was sourced from Kaggle:
* **[Szeged Weather 2006-2016](https://www.kaggle.com/datasets/budincsevity/szeged-weather)**

## 🛠️ Methodology

The project followed a standard data science workflow:

### 1. Data Cleaning and Preparation
After loading the dataset (96,000+ rows), the following cleaning steps were performed:
* **Irrelevant Columns:** Dropped the `Loud Cover` column as it contained 100% zero values.
* **Erroneous Data:** Filtered out 1,288 rows where `Pressure (millibars)` was 0, as this is a physical impossibility and indicates a data error.
* **Missing Values:** Removed the small number of rows containing `null` values in the `Precip Type` column.
* **Duplicates:** Checked for and removed any duplicate rows using `data.duplicated()`.
* **Type Conversion:** Converted the `Formatted Date` column from `object` to `datetime` to support potential time-series analysis in the future.

### 2. Exploratory Data Analysis (EDA)
Visual and statistical analysis was performed to answer the first two project questions:
* **Visualization:** Used `seaborn.regplot` to visualize the relationship between humidity and both actual & apparent temperature. Applied transparency (`alpha=0.1`) to the scatter plot to handle overplotting in the large dataset.
* **Correlation:** Calculated the Pearson correlation coefficient to numerically validate the visual findings.

### 3. Regression Modeling
A machine learning model was built to address the third project question (prediction):
* **Feature/Target:** `Humidity` was selected as the feature (X) and `Apparent Temperature (C)` as the target (y).
* **Data Splitting:** The data was split into 80% training and 20% test sets using `train_test_split` for fair model evaluation.
* **Scaling:** Features were scaled using `StandardScaler`, correctly applying `fit_transform` to the training set and `transform` to the test set.
* **Model 1: Linear Regression:** A baseline model was established.
* **Model 2: Polynomial Regression (degree=2):** A second model was tested to see if capturing any non-linear relationship would improve performance.

## 📊 Findings and Conclusion

### Analysis Findings (EDA)
1.  **Humidity vs. Temperature:** A **moderate-to-strong negative correlation of -0.63** was found. As humidity increases, temperature tends to decrease.
2.  **Humidity vs. Apparent Temperature:** A similar **moderate-to-strong negative correlation of -0.60** was found.

*(Tip: You can add a screenshot of your `regplot` (e.g., `plot.png`) to the repo and embed it here with `![Humidity vs. Apparent Temperature Plot](plot.png)`)*

### Modeling Results
The performance of both models on the test set was compared:

| Model | R-Squared (R²) | Mean Absolute Error (MAE) |
| :--- | :--- | :--- |
| **Simple Linear Regression** | **~0.366** | **~6.97 °C** |
| Polynomial Regression (d=2)| ~0.364 | ~6.96 °C |

### Conclusion
The Polynomial Regression model provided no significant improvement over the simple Linear Regression model (and in fact had a slightly lower R² score). This confirms that the relationship is, for the most part, linear.

In response to the project's main question: Yes, a model *can* be built to predict temperature from humidity, but this model is **not practically useful.**
* An **R² score of ~0.366** indicates that our model can only explain **36.6%** of the variance in apparent temperature.
* An **MAE of ~6.97 °C** means our model's predictions are, on average, wrong by **almost 7 degrees Celsius.**

This proves that **humidity alone is not a sufficient feature** to predict apparent temperature. A successful model would need to include other, more influential factors such as the actual `Temperature (C)`, `Wind Speed (km/h)`, etc.

## 🚀 How to Run This Project
To run this project on your local machine:
1.  Clone the repository (`git clone ...`).
2.  Create a virtual environment (e.g., `uv venv`).
3.  Install the required libraries. The `pyproject.toml` and `uv.lock` files are provided for replication (e.g., `uv pip sync`).
4.  Run the `main.ipynb` Jupyter Notebook.
