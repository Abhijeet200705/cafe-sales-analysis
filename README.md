# ☕ Cafe Sales Data Analysis

**Author:** Abhijeet Behera

An end-to-end data cleaning and exploratory data analysis (EDA) project using a dataset of 10,000 cafe transactions. The project uses Python to identify and handle data quality issues, explore sales patterns, and generate visualizations that help explain product performance, transaction values, payment preferences, and customer order locations.

---

## 📌 Project Overview

Raw sales data is not always ready for analysis. It can contain missing values, invalid entries, inconsistent formats, and values stored using incorrect data types. These issues can affect calculations and lead to misleading conclusions.

The goal of this project is to take a dirty cafe sales dataset, clean and prepare it for analysis, and then explore the resulting data to identify useful business insights.

The project covers two main stages:

1. **Data Cleaning and Preprocessing:** Inspecting the dataset, handling invalid and missing values, converting data types, and preparing consistent columns for analysis.
2. **Exploratory Data Analysis (EDA):** Using statistical summaries and visualizations to understand product sales, revenue distribution, transaction values, payment methods, locations, and sales trends.

## 🎯 Project Objectives

- Understand the structure and quality of a real-world transactional dataset.
- Identify missing, invalid, and inconsistent data.
- Apply suitable techniques to handle missing numerical and categorical values.
- Convert columns into appropriate data types for analysis.
- Explore product-wise sales quantity and revenue.
- Examine transaction spending and potential outliers.
- Compare payment methods and order locations.
- Analyze sales trends across weekdays and months.
- Communicate findings through clear charts and observations.

---

## 📂 Dataset

**Dataset:** Cafe Sales - Dirty Data for Cleaning Training  
**Source:** [Kaggle – Cafe Sales Dataset](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training)  
**Number of records:** 10,000 transactions

The dataset contains transaction-level information about cafe purchases. The columns used in the analysis include:

| Column | Description |
|---|---|
| `Transaction ID` | Identifier associated with a transaction |
| `Item` | Cafe product purchased |
| `Quantity` | Number of units purchased |
| `Price Per Unit` | Price of one unit of the product |
| `Total Spent` | Total amount spent in the transaction |
| `Payment Method` | Payment method used by the customer |
| `Location` | Order location, such as In-store or Takeaway |
| `Transaction Date` | Date on which the transaction occurred |

The source dataset contains deliberately introduced data quality problems, making it useful for practicing data cleaning and preprocessing.

---

## 🛠️ Tools and Libraries

The project is implemented in Python using the following tools:

| Tool / Library | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data loading, manipulation, cleaning, and grouping |
| NumPy | Numerical operations and missing-value handling |
| Matplotlib | Plotting and chart customization |
| Seaborn | Statistical visualizations, including box plots and heatmaps |
| Jupyter Notebook | Interactive environment for performing and documenting the analysis |

---

## 🧹 Data Cleaning and Preprocessing

The original dataset contains invalid entries and missing values. Before performing EDA, the data was inspected and cleaned to make the analysis more reliable.

### 1. Initial Data Inspection

The dataset was examined to understand its structure and identify data quality issues. This included checking the available columns, data types, missing values, and inconsistent entries.

### 2. Handling Invalid Values

- Entries such as `ERROR` and `UNKNOWN` were treated as missing values where applicable.
- Invalid entries were standardized so that they could be handled consistently during preprocessing.
- This helped prevent non-numerical text values from interfering with numerical calculations.

### 3. Data Type Conversion

- Numerical columns such as `Quantity`, `Price Per Unit`, and `Total Spent` were converted into appropriate numerical data types.
- `Transaction Date` was converted into a datetime format.
- Correct data types made it possible to perform arithmetic operations, grouping, and date-based analysis.

### 4. Handling Missing Numerical Values

Missing values in the numerical columns were handled as follows:

- **Quantity:** Missing values were filled using the median.
- **Price Per Unit:** Missing values were filled using the median.
- Median imputation was used instead of the mean to reduce the influence of unusually high or low values.

### 5. Recalculating Total Spent

Where `Total Spent` was missing, it was calculated using the available quantity and unit price:

```python
Total Spent = Quantity * Price Per Unit
```

This allowed missing transaction totals to be derived from the other numerical columns.

### 6. Handling Missing Categorical Values

- Missing text values were labelled as `Unknown`.
- This preserved the transaction records while making missing categorical information explicit.

### 7. Final Data Validation

After preprocessing, the cleaned dataset was reviewed to check that the columns were in suitable formats and that the data was ready for further analysis.

---

## 📊 Exploratory Data Analysis (EDA)

After cleaning the dataset, exploratory analysis was performed to understand the distribution of sales and identify patterns in the transactions.

The following visualizations and analyses are included in the notebook.

### 1. Box Plot – Outliers in Total Spent

A box plot was created using Seaborn to inspect the distribution of the `Total Spent` column and identify potential outliers.

```python
sns.boxplot(x=df["Total Spent"])
plt.title("Outliers in Total Spent")
plt.show()
```

**Observation:** The box plot shows a high-value observation around 25 beyond the upper whisker. This was treated as a potential outlier during inspection. Since an unusual transaction value is not automatically an error, genuine purchases were retained rather than removed solely because they appeared as outliers.

### 2. Quantity Sold by Item

A bar chart was used to compare the total quantity sold for each product.

```python
df.groupby("Item")["Quantity"].sum().sort_values(ascending=False).plot(kind="bar")
plt.title("Quantity Sold by Item")
plt.ylabel("Quantity")
plt.show()
```

**Observation:** Coffee recorded the highest number of units sold, indicating strong demand in terms of sales volume.

### 3. Revenue by Item

Product-wise revenue was compared to identify which items contributed the most and least to total sales.

**Observation:** Salad generated the highest revenue, while Cookies generated the lowest revenue. This also shows that the product with the highest quantity sold is not necessarily the product generating the highest revenue.

### 4. Payment Method Distribution

A chart was used to compare the usage of the available payment methods: Digital Wallet, Credit Card, and Cash.

**Observation:** All three payment methods had approximately similar usage. No single payment method dominated the transaction distribution.

### 5. Location Distribution

A pie chart was created to compare transactions from In-store and Takeaway orders.

```python
df[df["Location"] != "Unknown"]["Location"].value_counts().plot(
    kind="pie",
    autopct="%1.1f%%"
)
plt.title("Location")
plt.ylabel("")
plt.show()
```

**Observation:** The distribution was evenly divided:

- Takeaway: 50%
- In-store: 50%

This indicates an equal share of transactions between the two order locations in the analyzed data.

### 6. Revenue by Weekday

The transaction date was used to group total spending by weekday. This helps compare revenue across the days of the week.

```python
df.groupby(df["Transaction Date"].dt.day_name())["Total Spent"].sum().plot(kind="bar")
plt.title("Revenue by Weekday")
plt.ylabel("Revenue")
plt.show()
```

**Observation:** Weekday revenue was relatively steady, without a major difference in overall sales activity across the observed days.

### 7. Monthly Sales Trends

Transactions were also examined by month to understand how sales varied over the observed period.

**Observation:** Sales remained relatively consistent across months, with no major seasonal variation identified in the analysis.

### 8. Correlation Heatmap

A correlation heatmap can be used to examine the relationships between the numerical columns `Quantity`, `Price Per Unit`, and `Total Spent`.

The heatmap uses Pearson correlation coefficients to show the direction and strength of linear relationships between these variables.

```python
sns.heatmap(
    df[["Quantity", "Price Per Unit", "Total Spent"]].corr(),
    annot=True,
    cmap="Blues"
)
plt.title("Correlation")
plt.show()
```

**How to interpret it:**

- A value close to `+1` indicates a strong positive linear relationship.
- A value close to `-1` indicates a strong negative linear relationship.
- A value close to `0` indicates a weak linear relationship.

The actual correlation values should be interpreted from the generated heatmap. Correlation indicates association, not causation.

---

## 🔍 Key Findings

The analysis produced the following observations:

| Area | Finding |
|---|---|
| Highest Revenue Product | Salad |
| Highest Quantity Sold | Coffee |
| Lowest Revenue Product | Cookies |
| Monthly Sales | Relatively consistent across months |
| Weekday Revenue | Relatively steady across weekdays |
| Payment Methods | Digital Wallet, Credit Card, and Cash had approximately equal usage |
| Order Location | In-store and Takeaway each accounted for 50% |
| Transaction Spending | The median transaction value was approximately 8 |
| Outlier Analysis | A high-value observation around 25 appeared in the `Total Spent` box plot and was retained as a genuine purchase rather than automatically removed |

## 💡 Business Insights

- **Product performance:** Coffee has the highest sales volume, while Salad contributes the highest revenue. Product popularity and revenue contribution therefore provide different perspectives on performance.
- **Product improvement opportunities:** Cookies generated the lowest revenue among the analyzed products. The cafe could investigate product demand, pricing, and promotional opportunities.
- **Consistent sales activity:** Relatively steady monthly and weekday sales suggest that purchasing activity was distributed across the observed period.
- **Payment flexibility:** Similar usage across the three payment methods highlights the importance of continuing to support different payment preferences.
- **Order location:** The equal split between In-store and Takeaway transactions shows that both ordering options represent an important part of the cafe's sales activity.
- **Transaction values:** A median spending value of approximately 8 indicates that the middle transaction value is relatively small compared with the higher-value observations.

---

## ⚙️ Installation and Setup

Follow these steps to run the notebook locally.

### Prerequisites

- Python 3.8 or higher
- Jupyter Notebook
- Internet access to download the dataset from Kaggle

### 1. Clone the Repository

```bash
git clone https://github.com/Abhijeet200705/cafe-sales-analysis
```

### 2. Navigate to the Project Directory

```bash
cd C:\Users\KIIT\Desktop\eLabs\Cafe-Sales Analysis
```

### 3. Install the Required Libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 4. Download the Dataset

Download the dataset from [Kaggle](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training) and place the CSV file in the location expected by the notebook.

If your notebook uses a different dataset path, update the file path in the data-loading cell before running it.

### 5. Run the Notebook

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open `cafe_sales_analysis.ipynb` and select:

**Kernel → Restart & Run All**

Run all cells to reproduce the cleaning process, analysis, and visualizations.

---

## 📚 Learning Outcomes

This project provided practical experience with:

- Loading and inspecting a real-world dataset.
- Identifying missing and inconsistent values.
- Cleaning numerical and categorical columns.
- Applying median imputation.
- Converting columns into suitable data types.
- Working with datetime data in Pandas.
- Grouping and aggregating transaction data.
- Detecting and evaluating potential outliers.
- Performing exploratory data analysis.
- Creating charts using Matplotlib and Seaborn.
- Interpreting data patterns and communicating business insights.

---

## 🚀 Future Improvements

Possible extensions to this project include:

- Building an interactive dashboard using Power BI or Streamlit.
- Performing more detailed customer purchasing pattern analysis, if customer-level data is available.
- Comparing average transaction values across products and locations.
- Adding more detailed statistical analysis.
- Exploring sales forecasting using historical transaction data.
- Developing a reusable data cleaning pipeline.

---

## 🙏 Acknowledgement

The dataset used in this project was sourced from Kaggle:

[Cafe Sales - Dirty Data for Cleaning Training](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training)

---

**Developed by Abhijeet Behera**
