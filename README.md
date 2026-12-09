Customer Churn Analysis — Telecom Retention Dashboard (Power BI)
An interactive, two-page Power BI dashboard designed to analyze telecom customer churn, identify high-risk customer segments, and support retention decision-making using a dark navy and vibrant accent theme.

## Dashboard Preview

### Page 1: Customer Churn Analysis
![Customer Churn Analysis Dashboard - Page 1](./Customer%20Churn%20Analysis.png)

### Page 2: Retention & Risk
![Retention & Risk Dashboard - Page 2](./Retention%20%26%20risk.png)

---
Executive Summary (Key Metrics)
Total Customers: 7,032

Churned Customers: 1,869

Active Customers: 5,163

Overall Churn Rate: 26.58%

Dashboard Structure
Page 1: Customer Churn Analysis
Provides a high-level overview of customer retention across contracts, tenure, internet services, payment methods, demographics, and risk tiers.

Top Bar and Navigation: Contract Type slicer (All, Month-to-month, One year, Two year), Home Page and Next page navigation buttons, and a reset/refresh control.

KPI Cards: Total Customers (7032), Churned Customers (1869), Active Customers (5163), and Churn Rate (26.58%).

Total Customer and Churned Customers By Tenure: Tracks customer volume and churn trends across tenure.

Churn Rate % By Contract: Highlights Month-to-month (1655) as the primary source of churn compared to One year (166) and Two year (48).

Churned Customers By InternetService: Donut breakdown showing Fiber optic (69.4%) accounting for the largest share of churn, followed by DSL (24.56%) and No (6.05%).

Churned Customers By PaymentMethod: Shows Electronic check leading in churned customers ahead of Mailed check, Bank transfer (automatic), and Credit card (automatic).

Churned Customers % By SeniorCitizen: Compares churn distribution across senior (1) and non-senior (0) segments.

Total Customers and Churn Rate Text By RiskLevel: Visualizes customer distribution across Medium Risk (Amber), Low Risk (Green), and High Risk (Red).

Page 2: Retention and Risk
Focuses on deeper churn drivers, pricing and tenure behavior, risk segmentation, and actionable retention strategies.

KPI Summary Strip: Consistent top navigation and KPI cards (7032, 1869, 5163, 26.58%).

Monthly Charges vs Churn: Compares average monthly charges for churned (Yes) vs. retained (No) customers.

Count of Churn Rate By Tenure Group: Breaks down churn volume across tenure buckets (49+ Months, 0-12 Months, 25-48 Months, 13-24 Months).

Churned Customers % By Gender: Donut view comparing Female and Male churn shares.

Customer Risk Segmentation Table: Summarizes Total Customers and Churned Customers by RiskLevel:

High Risk: 856 total customers | 591 churned

Medium Risk: 3,487 total customers | 1,093 churned

Low Risk: 2,689 total customers | 185 churned

Total: 7,032 total customers | 1,869 churned

Business Recommendations:

Move Month-to-month users to yearly plans with offers.

Encourage Electronic check users to switch to Auto-pay.

Prioritize support for 0-12 months and Fiber optic users.

Risk Segmentation and Key Insights
Contract Sensitivity: Month-to-month subscribers churn at a significantly higher rate than long-term contract holders.

Payment Friction: Electronic check users experience noticeably higher churn than automatic payment users.

Early Lifecycle and Broadband: New customers (0-12 months) and Fiber optic users require proactive onboarding, service reliability, and value reinforcement.

Risk Logic:

High Risk: Month-to-month contract, tenure <= 12 months, and monthly charges > $70

Medium Risk: Moderate tenure or contract exposure

Low Risk: Long-tenured or lower-risk customer profiles

Visual Theme and Design Notes
Color Palette: Dark canvas and card aesthetic paired with Blue (#2196F3), Purple (#8B5CF6), Green (#10B981), Amber (#F59E0B), and Red (#EF4444) accents.

DAX and Modeling: Custom DAX measures (Total Customers, Churned Customers, Active Customers, Churn Rate, Churn Rate Text) and Tenure Group segmentation.

How to Use
Open the .pbix file in Power BI Desktop.

Use the Contract Type slicer at the top to filter visuals dynamically across the report.

Click Next page or Home Page (using Ctrl + Click in Power BI Desktop) to switch between Customer Churn Analysis and Retention and risk.
