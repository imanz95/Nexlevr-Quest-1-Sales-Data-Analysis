
# Sales Data Analysis Project – Nexlevr Beginner Data Analyst Track
### NexLevr – Data Analyst Training | Quest 1
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/imanz95/Nexlevr-Quest-1-Sales-Data-Analysis/blob/main/notebooks/Online_Retail_analysis.ipynb)

## Project Overview
This project focuses on exploring and analyzing an online retail dataset to identify sales trends, top-performing products, and customer purchasing behavior.

The analysis was conducted using Python and Pandas, with the results organized and presented in Excel.

## Dataset
- **Source:** UCI Machine Learning Repository – Online Retail Dataset
- **Period:** December 2010 – December 2011
- **Original Records:** 541,909
- **Dataset Type:** Online retail transactions

## Tools & Technologies
- Python
- Pandas
- Google Colab
- Microsoft Excel
- GitHub

## Data Cleaning
The dataset was reviewed and cleaned before analysis. The main steps included:

- Removing 5,268 duplicate records.
- Separating cancelled transactions.
- Separating inventory adjustment records.
- Separating zero-price and invalid-price records.
- Handling missing product descriptions.
- Creating a Revenue column using Quantity × Unit Price.

The cleaned dataset contains **524,878 transaction records**.

Customer IDs with missing values were retained in the cleaned dataset but excluded from repeat-customer calculations.

## Analysis & Key Findings

### 1. Best-Selling Products
Identified the top-performing products based on total quantity sold and total revenue.

- Top product by quantity: PAPER CRAFT, LITTLE BIRDIE.
- Top product by revenue: REGENCY CAKESTAND 3 TIER.

### 2. Best Sales Months
Analyzed monthly revenue and sales quantities.

- Best-performing month: November 2011.
- Total revenue: £1,503,866.78.

### 3. Top Countries
Compared sales performance across countries.

- Highest-performing country: United Kingdom.
- Total revenue: £9,001,744.09.

**Note:** The dataset contains country-level information rather than regional classifications, so countries were used for this analysis.

### 4. Average Order Value
Calculated the average revenue generated per invoice.

- Number of orders: 19,960.
- Average Order Value: £533.17.

### 5. Repeat Buyers
Analyzed customer purchasing frequency using available Customer IDs.

- Identified customers: 4,338.
- Repeat buyers: 2,845.
- Repeat buyer percentage: 65.58%.

## How to Run

1. Clone or download this repository.
2. Make sure Python is installed.
3. Install the required libraries:

   ```bash
   pip install pandas openpyxl jupyter
   ```

4. Extract the original dataset from `data/raw/Online Retail.zip`.
5. Open `notebooks/Online_Retail_analysis.ipynb` using Jupyter Notebook or Google Colab.
6. Update the dataset file path if necessary.
7. Run all notebook cells from top to bottom.

## Notes

- The original dataset is stored in `data/raw/`.
- The cleaned dataset is available in `data/processed/`.
- Excel analysis results are available in `reports/`.
- The analysis uses country-level data because the original dataset does not contain a region column.

## Repository Structure

```text
Nexlevr-Quest-1-Sales-Data-Analysis/
│
├── notebooks/
│   └── Sales_Analysis.ipynb
│
├── data/
│   └── Cleaned_Data.zip
│
├── reports/
│   └── Nexlevr_Sales_Analysis_Final.xlsx
│
└── README.md
```

## Project Deliverables
- Jupyter Notebook containing the Python data cleaning and analysis workflow.
- Cleaned dataset in ZIP format.
- Excel workbook containing analysis results and methodology.

## Conclusion
This project demonstrates a complete introductory data analysis workflow, from data cleaning and preparation to exploratory analysis and reporting.

It provided practical experience in using Python, Pandas, and Excel to extract meaningful insights from real-world retail transaction data.
