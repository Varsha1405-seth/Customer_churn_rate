# 📊 Telecom Customer Churn Analysis (ChurnQuest)

## 🧾 Project Overview

This project focuses on analyzing customer churn for a telecommunications company (Airtel scenario). The goal is to identify key factors influencing customer attrition and provide actionable insights to improve customer retention.

Customer churn is a critical business problem, as acquiring new customers is significantly more expensive than retaining existing ones. Through this analysis, we aim to understand customer behavior patterns and highlight areas where the business can intervene effectively.

---

## 🎯 Objectives

* Analyze customer data to identify churn patterns
* Determine key drivers influencing churn
* Segment customers based on behavior and usage
* Provide data-driven recommendations to reduce churn

---

## 📂 Dataset Description

The dataset contains customer-level information including:

* Account details (account length, area code)
* Subscription plans (international plan, voice mail plan)
* Usage metrics (day, evening, night, international minutes & calls)
* Billing information (charges across different time periods)
* Customer behavior (customer service calls)
* Target variable: **Churn (Yes/No)**

---

## 🛠️ Tools & Technologies Used

* **Microsoft Excel**

  * Pivot Tables
  * Conditional Formatting
  * Charts & Dashboards
  * Formulas (IF, CORREL, QUARTILE, etc.)

---

## 🔍 Methodology

### 1. Data Preparation

* Converted dataset into structured table format
* Created helper columns:

  * Churn Flag (Yes/No → 1/0)
  * Customer Service Call Segmentation
  * Tenure Segmentation

### 2. Exploratory Data Analysis (EDA)

* Used Pivot Tables for segmentation analysis
* Compared churn vs non-churn across multiple variables
* Analyzed usage patterns and billing behavior

### 3. Segmented Analysis

* Area-wise churn analysis
* Service call threshold analysis
* Tenure-based segmentation
* Plan-based and usage-based segmentation

### 4. Visualization

* Bar charts for churn comparison
* Scatter plots for usage vs charges
* Dashboard summarizing key insights

---

## 📊 Key Insights

### 🔥 1. Customer Service Calls – Strongest Driver

Customers with more than 3 service calls show significantly higher churn rates.
This indicates dissatisfaction and unresolved issues.

---

### 💰 2. High Charges Increase Churn

Customers with higher:

* Day call charges
* International call charges

are more likely to churn, suggesting pricing concerns.

---

### 🌍 3. International Plan Users Are High Risk

Customers subscribed to international plans exhibit higher churn, likely due to cost sensitivity.

---

### ⏳ 4. New Customers Churn More

Customers with lower account tenure are more likely to leave, indicating onboarding or early experience issues.

---

### 📈 5. High Usage Customers Are Also at Risk

Heavy users tend to churn due to higher billing, making them price-sensitive despite being high-value customers.

---

### 📩 6. Value-Added Services Improve Retention

Customers using features like voice mail show slightly lower churn rates, indicating the importance of service engagement.

---

## ⚠️ Challenges Faced

* Lack of detailed data (e.g., customer service call reasons)
* No time-based data for trend analysis
* Excel limitations for advanced clustering and modeling
* Identifying meaningful segments without overcomplicating analysis

---

## 💡 Recommendations

### 1. Improve Customer Service

* Reduce response time
* Implement proactive issue resolution
* Flag customers after 2+ complaints

---

### 2. Optimize Pricing Strategy

* Introduce affordable international plans
* Offer bundled packages for heavy users

---

### 3. Focus on New Customer Onboarding

* Improve initial experience
* Provide guided onboarding and support

---

### 4. Retain High-Value Customers

* Offer loyalty discounts
* Personalized plans for heavy users

---

### 5. Use Predictive Monitoring

* Identify high-risk customers early
* Trigger retention campaigns automatically

---

## 📊 Business Impact

Reducing churn by even a small percentage can:

* Increase customer lifetime value (CLV)
* Reduce acquisition costs
* Improve overall profitability

---

## 🚀 Conclusion

The analysis reveals that customer churn is primarily driven by service dissatisfaction and pricing issues. By improving customer support, optimizing pricing strategies, and targeting high-risk segments, the company can significantly enhance customer retention.

---

## 📌 Future Scope

* Implement machine learning models for churn prediction
* Perform time-series analysis for trend detection
* Incorporate customer feedback and sentiment analysis
* Build automated dashboards using Power BI or Tableau

---
