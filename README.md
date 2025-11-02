# 🎮 Video Game Sales Analysis — Ice Online Store

## 🧭 Project Overview
This project analyzes historical video game sales data for the online retailer **Ice**, which distributes video games worldwide.  
The objective is to identify key factors that influence a game’s commercial success — including platform, genre, user and critic reviews, and regional market trends.  

Insights from this analysis will support data-driven decisions for marketing and product planning.  
The dataset includes data up to **2016**, with the analysis conducted as if preparing for the **2017** campaign.

---

## 🗂️ Dataset Description
**File Path:** `/datasets/games.csv`

| Column | Description |
|:--|:--|
| `Name` | Game title |
| `Platform` | Platform (e.g., Xbox, PlayStation) |
| `Year_of_Release` | Year of release |
| `Genre` | Game genre |
| `NA_sales` | Sales in North America (USD million) |
| `EU_sales` | Sales in Europe (USD million) |
| `JP_sales` | Sales in Japan (USD million) |
| `Other_sales` | Sales in other regions (USD million) |
| `Critic_Score` | Expert review score (0–100) |
| `User_Score` | User review score (0–10) |
| `Rating` | ESRB age rating |

> **Note:** Data for 2016 may be incomplete.

---

## ⚙️ Project Steps

### 1. Data Preparation
- Loaded and reviewed the dataset.
- Standardized column names to lowercase.
- Converted data to appropriate data types.
- Addressed missing values and “TBD” entries with documented reasoning.
- Added a `total_sales` column representing the sum of all regional sales.

### 2. Exploratory Data Analysis (EDA)
- Examined the number of games released per year to assess data significance.
- Analyzed total sales by platform to identify leading, emerging, and declining systems.
- Evaluated platform life cycles to define a relevant time period for forecasting.
- Built box plots and scatter plots to visualize sales distribution and review impact.
- Assessed genre profitability and identified high- and low-performing categories.

### 3. Regional Analysis
For each region (**North America**, **Europe**, **Japan**):
- Determined the top five platforms by market share.
- Identified the top five genres by total sales.
- Analyzed variations in market preferences between regions.
- Evaluated the influence of ESRB ratings on regional sales performance.

### 4. Hypothesis Testing
**Tested Hypotheses:**
1. The average user ratings of **Xbox One** and **PC** games are the same.  
2. The average user ratings for **Action** and **Sports** genres differ.  

**Approach:**
- Defined null (H₀) and alternative (H₁) hypotheses.
- Selected statistical tests (e.g., Student’s t-test).
- Applied a chosen significance level (α).
- Interpreted results and documented conclusions.

---

## 🧰 Tools and Technologies
- **Python**: `pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`  
- **Jupyter Notebook** for code, analysis, and documentation  

---

## 📈 Key Outputs
- Cleaned and preprocessed dataset with calculated metrics.
- Visualizations showing platform and genre sales trends.
- Regional sales profiles and ESRB rating insights.
- Statistical test results validating or rejecting hypotheses.
- Summarized conclusions highlighting market trends and opportunities.

---

## 🧾 Summary of Findings
- Identified leading and declining gaming platforms globally.
- Highlighted the most profitable genres by sales and region.
- Established the correlation between critic/user reviews and game success.
- Mapped platform life cycles to anticipate future market trends.
- Provided recommendations for data-informed marketing strategy for 2017.

---
