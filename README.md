# HR Attrition Analysis - Power BI Project

## 📌 Project Overview

This project analyzes employee attrition patterns using the **IBM HR Analytics dataset (1,470 records)**. The goal of this project is to identify employee groups with elevated attrition risk and analyze the key factors driving turnover within these high-risk segments.

The dashboard is structured as a business-oriented tool, prioritizing data storytelling and actionable insights for HR decision-makers.

[**Dataset source**](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset/data)

---

## 🎯 Analytical Objectives

The analysis addresses four critical business questions:

* **Risk Segmentation:** Which employee groups exhibit the highest attrition rates?
* **Driver Attribution:** Is turnover primarily driven by demographic traits or organizational conditions?
* **Onboarding Impact:** Does high first-year attrition persist across all age and experience levels?
* **Control Levers:** Which factors (e.g., overtime, pay) are directly actionable by the organization?

---

## 🧠 Analytical Approach & Methodology

Since the dataset represents a **cross-sectional snapshot** (not a time-series), the methodology focuses on comparative pattern detection rather than trend forecasting.

### Key Steps & Technical Workflow:

1. **Data Acquisition \& ETL (Power Query):** Imported raw data and performed ETL processes, including header promotion, data type enforcement, removal of low-value columns,and value normalization.
2. **Data Modeling (Star Schema):** De-normalized the flat file into a star schema by separating facts (`FACT_Employees`) from dimensions, establishing one-to-many relationships for optimized filter propagation.
3. **Feature Engineering \& DAX:**
	* Created **Banding** for continuous variables such as Age, Income, and Tenure to enable categorical segmentation.
	* Developed descriptive labels for ordinal scales (1-4 satisfaction scores) using **DAX SWITCH logic** based on original dataset documentation.
	* Calculated core KPIs (Attrition Rate, Headcount, Attrition Count etc.) centralized in a dedicated measure table.
4. **UI/UX \& Data Storytelling:**
	* Designed interactive visualizations with dynamic **Tooltips** for deeper context.
	* Implemented **Slicers** and cross-filtering to allow end-users to drill down into specific employee segments (e.g., Department, Gender, Job Role).
	* Implemented **Pop-up Panels** (Insights) using bookmarks to deliver executive summaries without cluttering the main view.

---

## 🧱 Data Model & Design

The data model follows a **Star schema** to ensure performance and scalability.

All DAX logic is centralized in a dedicated `_KPIs` table for maintainability.

![Data Model View](images/model.png)

---

## 📊 Dashboard Structure

### Attrition Overview

This page establishes the baseline context, highlighting turnover patterns across demographics and career milestones.

Page Overview:

![Page 1 Overview](images/page1_overview.png)

Key Insights Panel:

![Page 1 Insights](images/page1_insights.png)

### Early Tenure Analysis (Deep Dive)

This page focuses on the most "actionable" segment: employees within their first year at the company.

Page Overview:

![Page 2 Overview](images/page2_overview.png)

Key Insights Panel:

![Page 2 Insights](images/page2_insights.png)

---

## 💡 Executive Summary & Recommendations

The analysis identified two distinct patterns. While some turnover is natural and concentrated among younger and early-career employees, the organizational impact becomes most visible in early-tenure groups.
Even after excluding early-career employees from the analysis, first-year attrition remains elevated, suggesting an onboarding-related structural issue rather than purely demographic churn.

1. **Primary Driver:** **Overtime** is the strongest and most persistent predictor of attrition among new hires.
2. **Compensation Gap:** Lower income bands show significantly higher turnover rates.
3. **Satisfaction Gap:** Leavers consistently report lower scores in Work-Life Balance and Environment Satisfaction across the board.
4. **Action Plan:** Improving the onboarding experience, clarifying workload expectations, and addressing compensation alignment are the most effective levers for reducing controllable attrition.

---

## 🛠 Tools & Technologies

* **Power BI:** Data visualization and dashboarding.
* **DAX:** Complex measures and dynamic tooltips.
* **Power Query:** Data transformation and cleaning.
* **Data Modeling:** Star Schema design.

---

## 🚀 How to Run the Dashboard
To view and interact with the Power BI report locally, follow these steps:

1. **Clone the repository** to your local machine.
2. **Open the `.pbix` file** in Power BI Desktop.
3. **Update the Data Source:**
    * In the **Home** tab, click on **Transform Data** -> **Edit Parameters**.
    * Update the `FilePath` parameter to point to the `dataset.csv` file located in your local project folder.
    * Click **Refresh** to refresh the data.

---

## 👨‍💻 Author

**Igor Ptaszek**

* [LinkedIn](https://www.linkedin.com/in/igor-ptaszek/)

* [GitHub](https://github.com/IgPtasze/)
