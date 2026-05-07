# 📈 Time Series Analysis & Forecasting of IDX Composite

## 📌 Problem

Stock market movements often contain patterns and trends that can be analyzed to support investment decision-making.
This project aims to analyze and forecast the **IDX Composite Index** using time series forecasting methods.

---

## 📊 Dataset

The dataset contains historical IDX Composite stock index data, including:

* Date
* Open
* High
* Low
* Close
* Adj Close
* Volume

---

## ⚙️ Methods Used

This project applies **Time Series Analysis** using:

* **ARIMA (AutoRegressive Integrated Moving Average)**
* **SARIMA (Seasonal ARIMA)**

Libraries used:

* pandas
* numpy
* matplotlib
* seaborn
* statsmodels
* pmdarima
* scikit-learn

---

## 🔍 Exploratory Data Analysis (EDA)

The analysis includes:

* Checking missing values
* Visualizing historical stock index movements
* Trend analysis
* Seasonal decomposition
* Time series visualization

---

## 🔮 Modeling Process

Steps performed in this project:

1. Import and preprocess the dataset
2. Split data into training and testing sets
3. Build forecasting models:

   * ARIMA
   * SARIMA
4. Perform forecasting on testing data
5. Compare forecasting performance
6. Evaluate models using error metrics

---

## 📈 Results

* Both ARIMA and SARIMA models were evaluated for forecasting performance
* Based on the Mean Absolute Percentage Error (MAPE) values, SARIMA achieved better forecasting accuracy than ARIMA
* The forecasting results were able to follow the overall trend of the IDX Composite index
* The analysis indicates that seasonal patterns were present in the dataset and were captured more effectively by SARIMA

---

## 📏 Evaluation Metrics

The models were evaluated using:

* Mean Squared Error (MSE)
* Mean Absolute Percentage Error (MAPE)

---

## 🖼️ Visualizations

This project includes several visualizations such as:

* Historical trend plots
* Forecasting plots
* Actual vs forecast comparison
* Seasonal decomposition plots

*(You can add screenshots inside an ************`images/`************ folder to improve the repository presentation.)*

---

## 🚀 How to Run

1. Clone this repository

```bash
git clone https://github.com/iwakkk/Time-Series-Analysis-for-IDX-Composite.git
```

2. Navigate to the project folder

```bash
cd Time-Series-Analysis-for-IDX-Composite
```

3. Install required libraries

```bash
pip install pandas numpy matplotlib seaborn statsmodels pmdarima scikit-learn jupyter
```

4. Open Jupyter Notebook

```bash
jupyter notebook
```

5. Run all cells in the notebook

---

## 💡 Insights

* Time series analysis can help identify market movement patterns
* SARIMA performed better because the dataset showed seasonal characteristics that influenced stock index movements
* Forecasting models can support data-driven financial analysis and investment insights

---

## 👨‍💻 Author

This project was created as part of a Data Science portfolio project.
