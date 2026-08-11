# 🚗 Used Car Price — Exploratory Data Analysis

<p align="center">

**An Exploratory Data Analysis of Used Car Pricing using CarDekho Data**

</p>

<p align="center">

[🌐 View Interactive EDA Report](https://used-car-eda-analysis.netlify.app)

</p>

---

## 📌 Project Overview

This project presents a comprehensive **Exploratory Data Analysis (EDA)** of a used-car dataset sourced from **CarDekho**.

The primary objective of this analysis is to understand the factors that influence **used car selling prices** and identify meaningful patterns, relationships, distributions, and potential outliers within the dataset.

The analysis follows a structured data-analysis workflow:

> **Data Understanding → Data Cleaning → Univariate Analysis → Bivariate Analysis → Multivariate Analysis → Outlier Analysis → Correlation Analysis → Insights → Conclusions**

This project is designed to provide a strong foundation for further **statistical analysis and machine learning-based used-car price prediction**.

---

## 🌐 Live EDA Report

### 🔗 Interactive Project Report

👉 **https://used-car-eda-analysis.netlify.app**

The live report provides a visual presentation of the complete exploratory analysis, including charts, statistical observations, and key findings.

---

## 🎯 Objectives

The major objectives of this project are:

* Understand the structure and characteristics of the dataset.
* Identify numerical and categorical variables.
* Check and handle missing values.
* Identify duplicate records and data-quality issues.
* Analyze the distribution of numerical variables.
* Understand categorical feature distributions.
* Study relationships between car characteristics and selling price.
* Analyze the effect of car age and kilometers driven on price.
* Detect and investigate potential outliers.
* Study correlations between numerical variables.
* Identify important factors associated with used-car prices.
* Generate business and analytical insights from the dataset.
* Prepare the dataset for potential machine learning applications.

---

## 📊 Dataset Information

The dataset contains information about used cars listed on CarDekho.

| Metric               |     Value |
| -------------------- | --------: |
| Total Records        | **4,340** |
| Total Features       |     **8** |
| Numerical Features   |     **3** |
| Categorical Features |     **5** |
| Missing Values       |     **0** |

### Dataset Features

| Feature         | Data Type | Description                   |
| --------------- | --------- | ----------------------------- |
| `name`          | Object    | Name/model of the car         |
| `year`          | Integer   | Manufacturing year of the car |
| `selling_price` | Integer   | Selling price of the car      |
| `km_driven`     | Integer   | Kilometers driven by the car  |
| `fuel`          | Object    | Fuel type used by the car     |
| `seller_type`   | Object    | Type of seller                |
| `transmission`  | Object    | Transmission type             |
| `owner`         | Object    | Previous ownership category   |

---

## 🧹 Data Cleaning & Preparation

Before performing visualization and analysis, the dataset was checked and prepared to ensure data quality.

### Data Cleaning Steps

The following checks were performed:

1. Dataset shape and structure
2. Column names and data types
3. Missing-value analysis
4. Duplicate-value analysis
5. Numerical summary statistics
6. Categorical-value analysis
7. Outlier detection
8. Validation of categorical variables
9. Preparation of data for visualization

### Missing Values

The dataset contains **no missing values** across the eight features.

```python
df.isnull().sum()
```

### Data Types

```python
df.info()
```

This was used to identify numerical and categorical variables before performing the appropriate analysis.

---

# 📈 Exploratory Data Analysis

The EDA was divided into three major sections:

### 1. Univariate Analysis

Analysis of individual variables to understand their distributions.

### 2. Bivariate Analysis

Analysis of relationships between two variables.

### 3. Multivariate Analysis

Analysis involving multiple variables simultaneously.

---

# 📊 Univariate Analysis

The following visualizations were used to understand individual variables:

### Numerical Features

* Selling Price Distribution
* Kilometers Driven Distribution
* Manufacturing Year Distribution
* Boxplots for numerical variables

### Categorical Features

* Fuel Type Distribution
* Seller Type Distribution
* Transmission Distribution
* Owner Distribution

These visualizations help identify:

* Distribution patterns
* Skewness
* Dominant categories
* Rare categories
* Potential outliers
* Spread and variability

---

# 🔍 Bivariate Analysis

Bivariate analysis was used to understand how individual features are related to the target variable:

### Important relationships analyzed

* `selling_price` vs `year`
* `selling_price` vs `km_driven`
* `selling_price` vs `fuel`
* `selling_price` vs `seller_type`
* `selling_price` vs `transmission`
* `selling_price` vs `owner`

These relationships help explain how vehicle characteristics and seller-related factors are associated with used-car prices.

---

# 📉 Multivariate Analysis

Multivariate analysis was performed to understand relationships among multiple numerical variables simultaneously.

### Major visualizations

* Correlation Heatmap
* Pairplot
* Multivariate scatter plots
* Group-based comparisons

The **correlation heatmap** provides an overview of linear relationships between numerical variables, while the **pairplot** helps visually examine distributions and relationships across multiple numerical features.

---

# 🌡️ Correlation Analysis

A correlation matrix was used to investigate relationships between numerical variables.

```python
corr = df.select_dtypes(include='number').corr()

sns.heatmap(
    corr,
    annot=True,
    cmap='coolwarm',
    fmt='.2f'
)

plt.title("Correlation Heatmap")
plt.show()
```

Correlation analysis helps identify:

* Positive relationships
* Negative relationships
* Weak relationships
* Potentially important numerical predictors

> **Note:** Correlation measures linear association and does not imply causation.

---

# 📦 Outlier Analysis

Boxplots and statistical methods were used to identify potential outliers in numerical variables.

The analysis particularly focused on:

* `selling_price`
* `km_driven`
* `year`

Outliers were investigated to determine whether they represented:

* Genuine high-value/low-value vehicles
* Unusually driven vehicles
* Data-entry problems
* Naturally extreme observations

Rather than automatically removing every outlier, the analysis considered the context of the observations before deciding how they should be treated.

---

# 🔎 Key Analytical Questions

The EDA attempts to answer important questions such as:

### 🚘 Pricing

* What is the distribution of used-car selling prices?
* Which factors are associated with higher selling prices?
* How does vehicle age affect selling price?
* Does mileage influence selling price?

### ⛽ Fuel

* Which fuel type is most common?
* Does selling price vary across fuel types?

### ⚙️ Transmission

* How are manual and automatic vehicles distributed?
* Is there a difference in selling prices between transmission types?

### 👤 Ownership

* How does the number of previous owners relate to selling price?
* Are first-owner cars generally priced differently?

### 🏪 Seller Type

* How are cars distributed across different seller types?
* Does seller type show differences in selling price?

---

# 💡 Key Insights

The EDA highlights several important patterns in the used-car market:

* **Vehicle age is an important factor associated with selling price.** Newer vehicles generally command higher prices than older vehicles.
* **Kilometers driven provides useful information about vehicle usage**, although mileage alone does not completely explain price differences.
* **Fuel type is associated with differences in price distributions**, reflecting differences in vehicle types and market demand.
* **Transmission type shows meaningful differences in the price distribution**, with automatic and manual cars occupying different segments of the market.
* **Ownership history can influence perceived vehicle value**, with first-owner vehicles generally being positioned differently from vehicles with multiple previous owners.
* **Seller type can also be associated with differences in pricing**, indicating that the selling channel may influence observed prices.
* The dataset contains **potential outliers**, particularly in variables such as selling price and kilometers driven, which should be interpreted carefully rather than removed automatically.
* The relationship between numerical variables provides useful information for future **machine learning price-prediction models**.

> These observations describe associations found during EDA and should not be interpreted as causal relationships.

---

# 🧠 Business Insights

From a used-car marketplace perspective, the analysis suggests that pricing decisions should consider multiple factors simultaneously rather than relying on a single variable.

A car's:

**Age + Mileage + Fuel Type + Transmission + Ownership + Seller Type**

can collectively provide a more informative picture of its expected market value.

This can be useful for:

* Used-car dealerships
* Online automobile marketplaces
* Individual sellers
* Buyers
* Vehicle valuation systems
* Price prediction models

---

# 🛠️ Technologies & Libraries

The project was developed using Python and popular data-analysis libraries.

| Technology          | Purpose                   |
| ------------------- | ------------------------- |
| 🐍 Python           | Programming language      |
| 🐼 Pandas           | Data manipulation         |
| 🔢 NumPy            | Numerical operations      |
| 📊 Matplotlib       | Data visualization        |
| 📈 Seaborn          | Statistical visualization |
| 📓 Jupyter Notebook | Analysis environment      |
| 🌐 Netlify          | Deployment of EDA report  |
| 🔧 GitHub           | Project version control   |

---

# 📂 Project Structure

```text
used-car-eda/
│
├── 📄 CAR DETAILS FROM CAR DEKHO.csv
│
├── 📓 Used_Car_EDA.ipynb
│
├── 📄 README.md
│
├── 📊 Used_Car_EDA_Report.html
│
└── 📁 images/
    ├── price_distribution.png
    ├── km_distribution.png
    ├── year_distribution.png
    ├── fuel_distribution.png
    ├── transmission_distribution.png
    ├── seller_type_distribution.png
    ├── owner_distribution.png
    ├── correlation_heatmap.png
    └── pairplot.png
```

---

# 🚀 Project Workflow

```text
                 ┌──────────────────┐
                 │   Raw Dataset    │
                 └────────┬─────────┘
                          ↓
                 ┌──────────────────┐
                 │ Data Understanding│
                 └────────┬─────────┘
                          ↓
                 ┌──────────────────┐
                 │ Data Cleaning    │
                 └────────┬─────────┘
                          ↓
                 ┌──────────────────┐
                 │ Univariate EDA   │
                 └────────┬─────────┘
                          ↓
                 ┌──────────────────┐
                 │ Bivariate EDA    │
                 └────────┬─────────┘
                          ↓
                 ┌──────────────────┐
                 │ Multivariate EDA │
                 └────────┬─────────┘
                          ↓
                 ┌──────────────────┐
                 │ Outlier Analysis │
                 └────────┬─────────┘
                          ↓
                 ┌──────────────────┐
                 │ Correlation      │
                 │ Analysis         │
                 └────────┬─────────┘
                          ↓
                 ┌──────────────────┐
                 │ Key Insights     │
                 └────────┬─────────┘
                          ↓
                 ┌──────────────────┐
                 │ Final Conclusion │
                 └──────────────────┘
```

---

# 📌 Future Scope

This EDA can be extended into a complete machine-learning project.

### Possible next steps:

* Feature Engineering
* Encoding categorical variables
* Train/Test Split
* Linear Regression
* Multiple Linear Regression
* Decision Tree Regression
* Random Forest Regression
* Gradient Boosting
* XGBoost
* Model evaluation using:

  * MAE
  * MSE
  * RMSE
  * R² Score
* Hyperparameter tuning
* Feature importance analysis
* Model deployment

The ultimate goal could be to develop a **Used Car Price Prediction System** capable of estimating the expected selling price of a vehicle based on its characteristics.

---

# 📊 Project Outcome

This project demonstrates how Exploratory Data Analysis can transform raw automobile data into meaningful insights.

The analysis provides an understanding of:

> **What the data looks like → How the variables behave → How variables are related → Which factors are associated with price → What insights can be used for further modeling**

The EDA therefore acts as an important foundation for building a reliable **used-car price prediction model**.

---

# 🌐 Live Dashboard / Report

### Explore the complete analysis:

**🔗 https://used-car-eda-analysis.netlify.app**

---

# 👨‍💻 Author

**Tirath Singh**

Aspiring Data Scientist | Data Analysis | Machine Learning | Statistics

I am interested in using data to discover meaningful patterns, generate insights, and build practical machine-learning solutions.

---

# ⭐ If You Found This Project Useful

If you found this project helpful or interesting:

⭐ **Star this repository**

🍴 **Fork the repository**

💬 **Share your feedback**

🔗 **Connect with me on LinkedIn**

---

## 📜 Disclaimer

This project is intended for **educational and analytical purposes**.

The observations and insights presented are based on exploratory analysis of the available dataset and should not be considered definitive market valuations or causal conclusions.
