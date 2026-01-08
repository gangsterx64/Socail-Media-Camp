# 📣 Social Media Campaign Performance Tracker

## 📌 Project Overview
This project analyzes **social media ad campaign data** (Facebook / Instagram) to evaluate **campaign performance, engagement, CTR, CPC, and ROI**.

The workflow uses **Python for data cleaning and metric calculation** and **Power BI / Google Looker Studio for dashboard visualization and storytelling**.

---

## 🎯 Objectives
- Clean and preprocess raw campaign data using Python
- Analyze engagement and performance metrics
- Compare campaign effectiveness across platforms
- Measure return on investment (ROI)
- Build an interactive performance tracking dashboard

---

## 🧰 Tools & Technologies
- **Python (Pandas)** – Data cleaning and metric calculation  
- **Power BI** – Dashboard creation and KPI analysis  
- **Google Looker Studio** – Campaign reporting (optional)  
- **Excel / Google Sheets** – Raw data source  
- **Canva (Optional)** – Dashboard presentation visuals  

---

## 🗂️ Dataset Description
The campaign dataset typically includes:
- Campaign Name  
- Platform (Facebook / Instagram)  
- Impressions  
- Clicks  
- Spend  
- Conversions  
- Revenue  

---

## 🐍 Data Cleaning Using Python
Python is used to clean raw campaign data before loading it into BI tools.

### Cleaning Steps:
- Remove duplicate campaign records
- Handle missing and zero values
- Standardize column names
- Convert numeric fields to correct data types
- Calculate derived metrics

### Sample Python Code
```python
import pandas as pd

df = pd.read_csv("social_media_campaign_data.csv")

# Remove duplicates
df = df.drop_duplicates()

# Standardize column names
df.columns = df.columns.str.lower().str.replace(" ", "_")

# Convert numeric columns
numeric_cols = ["impressions", "clicks", "spend", "conversions", "revenue"]
df[numeric_cols] = df[numeric_cols].apply(pd.to_numeric, errors="coerce")

# Calculate metrics
df["ctr"] = df["clicks"] / df["impressions"]
df["cpc"] = df["spend"] / df["clicks"]
df["roi"] = (df["revenue"] - df["spend"]) / df["spend"]

# Save cleaned data
df.to_csv("cleaned_campaign_data.csv", index=False)

```

## 📐 Key Metrics Tracked
Impressions

Clicks

CTR (Click Through Rate)

CPC (Cost per Click)

Conversions

Revenue

ROI (Return on Investment)

## 📊 Dashboard Features
The dashboard includes:

KPI cards (Spend, Clicks, CTR, ROI)

Campaign-wise performance comparison

Platform-wise engagement analysis

Spend vs Revenue visualization

Interactive filters for campaign and platform

## 📦 Deliverables
Python script for data cleaning and metric calculation

Cleaned campaign dataset

Power BI / Looker Studio dashboard

Performance insights and documentation

## 💡 Business Value
This project helps marketing teams:

Identify high-performing campaigns

Optimize ad spend

Improve engagement and ROI

Make data-driven marketing decisions

## 🚀 How to Run the Project
Export campaign data from Ads Manager (CSV)

Clean and process data using Python

Load cleaned data into Power BI or Looker Studio

Build dashboards and KPIs

Share insights with stakeholders

## 🔮 Future Enhancements
Automated data pipelines

Campaign A/B performance analysis

Audience segmentation

Time-based performance tracking

## 👤 Author
Jitesh
Data Analyst | Python | Power BI | Marketing Analytics