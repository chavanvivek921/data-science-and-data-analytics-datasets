# Data Science and Data Analytics Datasets

Explore 30 IEEE DataPort studies across ten topics. Each guide pairs a research question with a field dictionary, suggested metrics and exercises for Python, SQL and Power BI.

**[Browse the catalog](DATASET_CATALOG.md)** · [Filterable CSV index](catalog.csv) · [Download instructions](DOWNLOADS.md) · [Contributing](CONTRIBUTING.md)

## Public files

[Browse all 33 source files and their availability](LIBRARY.md)

- [Milan solar ZIP](10_time_series_analytics/milan_solar/data/Dataset-SolarTechLab.zip) · 525,601 minute readings · Compare output across hours of the day.
- [survey_counts.csv](03_healthcare_analytics/diabetes_survey/data/survey_counts.csv) · 21 rows · Filter to BMI and compare class shares by code. Label each bar with its denominator. [Guide](03_healthcare_analytics/diabetes_survey/)
- [clip_measurements.csv](08_machine_learning/hindi_speech/data/clip_measurements.csv) · 600 rows · Compare median duration and the 90th percentile across the two splits using a box plot. [Guide](08_machine_learning/hindi_speech/)
- [monthly_bills.csv](10_time_series_analytics/household_bills/data/monthly_bills.csv) · 26 rows · Plot the median by month for each cohort. Compare the two lines only where their dates overlap. [Guide](10_time_series_analytics/household_bills/)

## Start with ten projects

Choose a project below. Read its source notes before downloading. Try the question in Python, reproduce the metric in SQL and compare both answers with the dashboard.

| Topic | Project | Question |
|---|---|---|
| Business and sales | [A Dataset on Product Diversity and Performance in Livestreaming E-commerce](01_business_sales_analytics/livestream_sales/) | Does the relationship between price mix and GMV persist within audience bands? |
| Finance | [Loan Applications and Credit Risk Data](02_financial_analytics/loan_applications/) | How often do approval rates vary across loan purposes? |
| Healthcare | [Process task durations in a hospital billing process](03_healthcare_analytics/hospital_billing/) | Which path has the longest upper tail? |
| Human resources | [Placement Statistics of Indian Engineering Colleges: Admissions, Training, and Salaries (2022–2024)](04_hr_analytics/engineering_placements/) | Did recruiter participation and placement counts move together? |
| Marketing | [WA_Fn-UseC_-Telco-Customer-Churn](05_marketing_analytics/telecom_churn/) | Which customer groups have the largest gap in observed churn? |
| Supply chain and logistics | [Conveyor Blockages at a Food Logistics Warehouse](06_supply_chain_logistics/warehouse_arrivals/) | Which lanes face arrival bursts during low crane availability? |
| Agriculture and environment | [AgriSense DataHub: A Multi-Station Agro-Weather Dataset from 25 Indian Stations Across 18 States for Crop Stress Risk Analysis.](07_agriculture_environment/agrisense_weather/) | Which stations have the most missing five-minute intervals? |
| Machine learning | [Russian Cursive Handwriting (RCH) Dataset](08_machine_learning/russian_cursive/) | Does recognition quality deteriorate for longer words? |
| IoT and big data | [AquaIntel: Multi-Sensor IoT Telemetry for Smart Water Management & Anomaly Detection](09_iot_big_data/aquaintel/) | How does flow vary by soil while the pump is on? |
| Time series | [Personalized Home Electricity price forecasting](10_time_series_analytics/household_bills/) | How stable are bills across adjacent months? |

## What is included

Start with the [Milan solar project](10_time_series_analytics/milan_solar/). Its [original ZIP](10_time_series_analytics/milan_solar/data/Dataset-SolarTechLab.zip) contains 525,601 one-minute readings and seven fields. Three more studies include derived CSVs. All guides link to IEEE. IEEE lists four open-access records and 26 subscription records. Both routes require IEEE sign-in. Subscription originals belong outside the public repository. The [manual list](DOWNLOADS.md) groups all files by access type.

[File verification notes](VERIFICATION.md) distinguish direct checks from author-reported scope. A session, image, graph node or household is not necessarily a row. Check the file grain and denominators before calculating KPIs. Counts marked unverified remain open for inspection.

## Practice workspace

Use [Python and notebooks](notebooks/), [SQL](sql/) and [Power BI](power_bi/) for your analyses. Start with the included CSV index to compare coverage by category even before downloading a study. Keep restricted inputs and embedded data out of public outputs.
