# EDA_Project_ShopperBehaviour

# 🛒 E-Commerce Shopper Behaviour Analysis - README

## 🎯 Project Overview
**Objectives**
- **Primary Goal:** Perform Exploratory Data Analysis on an e-commerce shopper dataset
- **Business Focus:** Understand spending, engagement and purchase behaviour
- **Deliverables:** End-to-end analysis with data-based recommendations

## Dataset Information
- **Domain:** E-commerce and Consumer Behaviour Analytics
- **Scope:** 1,000,000 shoppers, 60 variables, 10 countries
- **Key Variables:** Monthly spend, order value, weekly purchases, device, payment method, product category, loyalty
- **Last Purchase Dates:** 1 January 2025 to 1 January 2027

## 📥 Dataset Download
- **File:** e_commerce_shopper_behaviour_and_lifestyle (CSV or zip)
- **Google Drive:** [Download the dataset](https://drive.google.com/file/d/1L02ROA5GEeKFr-UyXLjARQQuaFOStaGe/view?usp=sharing)

Download the file, then upload it when the first notebook cell asks for it.

## 🔍 Analysis Framework - 5 Phase Approach

## 📋 Phase 1: Data Foundation & Quality Assessment
**Objective:** Prepare reliable data for analysis
- Dataset loading and exploration
- Missing value and data type check (no missing values)
- Duplicate check (no duplicates) and column name cleaning
- Creation of spend bands and order value bands

**Deliverables:** Analysis-ready dataset

## 📊 Phase 2: Descriptive Analysis
**Objective:** Understand distributions and basic patterns
- Summary statistics, histograms and box plots
- Count plots and donut charts
- Trends by last purchase date

**Deliverables:** Descriptive overview of shoppers

## 🔍 Phase 3: Pattern Recognition
**Objective:** Study relationships between variables
- Spend and purchases by category, device and payment method
- Correlation heatmaps, pair plot and bubble plot
- Loyalty, coupon, referral and engagement analysis

**Deliverables:** Bivariate and multivariate visual insights

## 🎯 Phase 4: Segmentation and Modeling
**Objective:** Group shoppers and detect unusual records
- K-Means segmentation with PCA
- Radar chart and parallel coordinates
- Random Forest feature importance
- Isolation Forest outlier detection

**Deliverables:** Shopper segments, feature rankings and outliers

## 📋 Phase 5: Business Summary
**Objective:** Summarise results
- Business KPI summary
- Business questions for the final report

**Deliverables:** Summary with recommendations

## 📈 Key Findings & Insights

## 🎯 Shopper Insights
- Mobile is the main device (60.0%), followed by Desktop (30.0%) and Tablet (10.0%)
- Six payment methods have almost equal shares (about 16.7% each)
- Eight product categories have almost equal shares (about 12.5% each)

## 💰 Spending and Loyalty
- Mean monthly spend is 2,498.78 and the median is 2,498
- Mean average order value is 255.03
- 39.9% of shoppers spend more than 3,000 a month
- Spend is nearly the same across categories, countries and urban or rural areas
- Loyalty members and non-members show similar spend and order value

## ⭐ Engagement and Conversion
- Mean purchase conversion rate is 50.0
- Cart abandonment is about 40 on all three devices
- Cart abandonment and impulse buying score are strongly correlated (0.96)
- Other key metrics show almost no correlation

## 👥 Shopper Segments
| Segment | Weekly Purchases | Coupon Usage | Referrals |
|---|---|---|---|
| 0 | 9.25 | 0.84 | 7.98 |
| 1 | 4.29 | 3.17 | 4.64 |
| 2 | 10.74 | 0.84 | 2.02 |
| 3 | 15.70 | 3.17 | 5.39 |

Mean monthly spend is similar in all four segments.

## 📅 Temporal Trend Analysis
- Monthly shopper counts stay broadly stable, at roughly 38,000 to 43,000
- The sharp drop in January 2027 is because it covers only one day

## ⚠️ Limitations
- Near-zero correlations and even category shares suggest the data may be synthetic
- Feature importance was not checked on test data, so it should not be read as cause or predictive strength
- Some purchase dates may be later than the date of analysis and should be verified
- The dataset has no city, region, festival or product-level fields

## 🛠️ Technical Implementation
**Technologies Used:** Python

## Core Libraries
- pandas and numpy: data handling
- matplotlib and seaborn: visualization
- scipy: scientific computing
- scikit-learn: segmentation, modeling and outlier detection

## Analysis Tools
- Google Colab

## Project Structure
```text
shopper-behaviour-analysis/
├── e_commerce_shopper_behaviour_and_lifestyle__Debanjan_Banik.ipynb
├── e_commerce_shopper_behaviour_and_lifestyle.csv
└── README.md
```

## Analysis Methodology
- **Visualization-First:** Charts used to identify patterns
- **Business-Focused:** Analysis linked to business questions
- **Reproducible:** Fixed random seed for sampling and models

## 🎯 Strategic Recommendations Summary

## Priority 1 - Immediate Actions (0-30 days)
- Verify the data source and the purchase dates
- Check the link between impulse buying and cart abandonment

## Priority 2 - Short-term Initiatives (1-3 months)
- A/B test offers for segments with different coupon use and purchase frequency
- Test loyalty program changes, since members do not currently spend more

## Priority 3 - Long-term Strategy (3-12 months)
- Collect transaction-level data with city, region and festival fields
- Build and test prediction models on that data

## 📊 Key Performance Indicators
| Metric | Current Value |
|---|---|
| Mean monthly spend | 2,498.78 |
| Mean average order value | 255.03 |
| Mean weekly purchases | 9.99 |
| Mean purchase conversion rate | 50.0 |
| Loyalty membership share | 49.98% |

## 🚀 Getting Started
1. Download the dataset from the Google Drive link above
2. Open the notebook in Google Colab
3. Select **Runtime → Run all**
4. Upload the dataset (CSV or zip) when asked

## 📋 Analysis Execution Guide
- **Data Preparation:** Sections 1-6
- **Exploratory Analysis:** Sections 7-9
- **Pattern Recognition:** Sections 10-13
- **Modeling:** Section 14
- **Business Summary:** Sections 15-16

## 🏆 Acknowledgments
- The dataset provider
- The open-source Python community

## 📄 License
This project is for educational and research purposes.

## 🎯 Executive Summary
This project analyzed 1,000,000 shopper records through cleaning, visualization, segmentation and modeling. Spending is very similar across most groups, and the four segments differ mainly in purchase frequency, coupon use and referrals.

## Result
A complete analysis workflow, with clear limits on what this dataset can support.

**Data Analyst:** Debanjan Banik
