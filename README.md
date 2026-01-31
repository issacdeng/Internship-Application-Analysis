# Internship Application Analysis
This project analyzes internship application outcomes to understand conversion rates, response times, and the effectiveness of different application strategies. The goal was to treat the application process as a data pipeline and identify areas for optimization.

## Tools Used
- SQL (Microsoft Access)
- Microsoft Excel (Data Cleaning)
- Power BI (Dashboard and Visualization)

## Data Description
The dataset was randomally generated through AI to include internship applications with attributes such as company, industry, role, application source, current stage, outcome, and response time. Utilized SQL queries to create aggregated metrics then utilized Power BI for visualization.

## Key Metrics
- Total Applications
- Overall Offer Rate
- Average Response Time (Days)
- Application Funnel by Stage
- Offer Rate by Source and Company

## Dashboard Pages
### Executive Overview
Provides a higher-level view of KPIs and a funnel view of the application process breaking down stages.
<img src="Executive_Overview.png" width="700">

### Strategy Insights
Highlights offer rates broken down by application source and company to identify higher performing strategies.
<img src="Strategy_Insights.png" width="700">

## Key Insights
- Applications through Handshake and Referrals deemed to result in higher offer rates compared to Company Website, LinkedIn, Career Fair, and Recruiter Outreach. 
- There were more drop-offs/ rejections after interviews indicating the candidate passed initial screenings such as Resume Review but failed the Interview Process.
- Identified low yield company analysis where applications weren't converting to offer rates to save time. 

## Files Included
- [`Internship_Application_Analytics.pbix`](Internship_Application_Analytics.pbix) - Power BI dashboard with the KPIs and application funnel analysis, built using SQL queries
- [`SQL_Queries`](SQL_Queries) - SQL queries used to compute application funnel metrics, conversion rates, response time, etc.
- [`internship_applications_clean.xlsx`](internship_applications_clean.xlsx) - Cleaned version of the dataset used for analysis and visualization
- [`Internship_Application.accdb`](Internship_Application.accdb) - Microsoft Access database used to run SQL queries prior to visualization
- [`Executive_Overview.png`](Executive_Overview.png) - Exported image of the Executive Overview dashboard page
- [`Strategy_Insights.png`](Strategy_Insights.png) - Exported image of the Strategy Insights dashboard page
- [`README.md`](README.md) - Project overview, methodology, and key insights
