# 🌍 AQIStats: Air Quality Index Analysis & Prediction

## Overview
AQIStats is an end-to-end data science and statistical machine learning project designed to analyze and predict the Air Quality Index (AQI) of various Indian cities. Built in accordance with academic statistical methods, the project applies comprehensive ETL processes, descriptive statistics, Principal Component Analysis (PCA), and Multiple Linear Regression (MLR) to forecast AQI based on historical pollutant concentrations.

## 📂 Project Structure
```text
aqistats/
├── datasets/                 # Raw and processed data
│   ├── city_day.csv          # City-level historical data
│   ├── station_day.csv       # Station-level historical data
│   ├── stations.csv          # Metadata mapping stations to cities
│   └── training_data.csv     # Consolidated, cleaned ETL output
├── models/                   # Serialized Machine Learning models
│   ├── scaler.pkl            # StandardScaler object
│   ├── pca_model.pkl         # PCA transformation model
│   └── mlr_model.pkl         # Multiple Linear Regression model
├── notebooks/                # Jupyter Notebooks
│   └── analysis.ipynb        # Main project notebook (Parts 1-4)
├── visualizations/           # Generated statistical graphs
│   ├── aqi_histogram.png
│   ├── pca_variance.png
│   ├── residual_plot.png
│   └── ...
├── .gitignore
└── README.md
```

## 🛠️ Project Modules

This project is divided into four sequential phases, executed within `notebooks/analysis.ipynb`:

### Part 1: Data Consolidation & Preprocessing (ETL)
* Merges disjointed station and city-level datasets using relational mapping.
* Handles missing data by imputing statistical medians.
* Extracts time-series features (Year, Month, Day).
* Generates foundational descriptive statistics and visualizations (Histograms, Boxplots, Correlation Matrices) to analyze measures of central tendency and dispersion.

### Part 2: Machine Learning Pipeline
* **Dimensionality Reduction:** Applies standard scaling and **Principal Component Analysis (PCA)** to resolve multicollinearity among 12 highly correlated pollutants, retaining 90%+ of the variance.
* **Predictive Modeling:** Trains a **Multiple Linear Regression (MLR)** model on the principal components and time features to predict overall AQI.
* **Regression Inference:** Evaluates the model using $R^2$ and RMSE, and validates statistical assumptions (Homoscedasticity, Normality) through rigorous Residual Analysis.

### Part 3: Data Presentation
* Programmatically generates course-aligned visualizations.
* Includes Qualitative graphs (Pie Charts, Bar Graphs) for AQI categories.
* Includes Quantitative graphs (Frequency Polygons, Scatter Plots) for continuous variables.
* Plots a multidimensional PCA H-Plot to visualize variance separation.

### Part 4: Interactive Search Engine
* Deploys the trained `.pkl` models into an interactive, text-based terminal loop directly inside the notebook.
* Utilizes custom fuzzy-string matching so users can query specific cities and months (e.g., `"Delhi Nov"` or `"Mumbai 5"`).
* Dynamically filters historical data and runs it through the Scaler $\rightarrow$ PCA $\rightarrow$ MLR pipeline to output real-time historical averages and AI predictions.

## 💻 Technologies Used
* **Language:** Python 3.x
* **Data Manipulation:** `pandas`, `numpy`
* **Machine Learning:** `scikit-learn`
* **Visualizations:** `matplotlib`, `seaborn`
* **Model Deployment:** `joblib`

## 🚀 How to Run
1. Clone this repository to your local machine.
2. Ensure you have the required Python libraries installed:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn joblib
   ```
3. Open `notebooks/analysis.ipynb` using Jupyter Notebook or Jupyter Lab.
4. Run the cells sequentially from Part 1 to Part 4.
5. In the final cell (Part 4), interact with the text prompt to query specific cities and generate live AQI predictions. Type `exit` to close the loop.

---
*Developed as a comprehensive application of Statistical Methods and Machine Learning.*


## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
