# File verification

Checked on 13 December 2026. CSV row counts exclude the header unless noted. Archive counts refer to members or data lines as specified. Files were read in place without changing the originals. Only the SolarTechLab archive is redistributed here.

| Study | Verified scope | Notes |
|---|---|---|
| [A Dataset on Product Diversity and Performance in Livestreaming E-commerce](01_business_sales_analytics/livestream_sales/) | 1,802 rows · 77 columns | The source describes 1,556 sessions. Resolve the observation grain before counting sessions. |
| [Dairy Supply Chain Sales Dataset](01_business_sales_analytics/dairy_sales/) | 21 workbooks · 13 source-reported features | The archive contains individual product-year workbooks. Confirm common headers before appending. |
| [Peruvian e-commerce product-matching](01_business_sales_analytics/peru_product_matching/) | 2 CSV files · See archive | The ZIP contains two separate CSV tables. Verify the match key before joining. |
| [Loan Applications and Credit Risk Data](02_financial_analytics/loan_applications/) | 20,000 rows · 37 columns | Counts include the decision field in the column total. |
| [Integrated Financial Dataset for Malayan Banking Berhad Stock Prediction](02_financial_analytics/malayan_bank_market/) | 7,336 rows · 11 columns | Use Date as the time axis and verify trading-day alignment. |
| [banking sector data for loans](02_financial_analytics/bank_loan_quality/) | 29,723 data lines · 60 ARFF attributes | The ZIP contains an ARFF file despite its CSV-style name. The 67 attributes described by the source refer to the original database. |
| [Process task durations in a hospital billing process](03_healthcare_analytics/hospital_billing/) | 101,382 duration rows · 1 column per CSV | The time column contains 937, 49,804, 19,133 and 31,508 observations in CN_B, CO_B, N_F and CD_F respectively. These are task observations, not distinct patients. |
| [Cross-sectional Type 2 Diabetes Survey of Saudi Arabia (Western Province)](03_healthcare_analytics/diabetes_survey/) | 4,896 rows · 7 columns | The file contains six coded predictors and one class field. Check the response codebook before interpreting the categories. |
| [Placement Statistics of Indian Engineering Colleges: Admissions, Training, and Salaries (2022–2024)](04_hr_analytics/engineering_placements/) | 180 rows · 31 columns | Check institution spelling before grouping by year. |
| [Job-Skills](04_hr_analytics/job_skills/) | 3,671 rows · 2 columns | Use a semicolon delimiter. The headers are search_keyword and skill. |
| [AI Training Jobs and Pay: Listed Hourly Pay from AI Training Platform Job Boards](04_hr_analytics/ai_job_pay/) | 4,269 role rows · 20 columns in roles.csv | Counts refer to roles.csv only. |
| [WA_Fn-UseC_-Telco-Customer-Churn](05_marketing_analytics/telecom_churn/) | 7,043 rows · 20 columns | The source describes 21 fields upstream. This CSV omits customer ID. |
| [Online Shoppers Purchasing Intention Dataset](05_marketing_analytics/shopping_intention/) | 12,330 rows · 18 columns | Revenue is included in the field count. |
| [Indian E-Commerce Product Reviews Dataset for Sentiment Classification Using Large Language Models and Autoencoder](05_marketing_analytics/review_sentiment/) | 800 reviews · See data_dictionary.csv | Counted the review file separately from the supplied train, validation and test splits. |
| [Public Transportation Infrastructure Coupled Networks](06_supply_chain_logistics/chengdu_transit/) | 1,407 bus and 16 subway lines · Route lists and GeoJSON | The published graph size refers to a derived network. Raw route files contain ordered stop lists. |
| [AgriSense DataHub: A Multi-Station Agro-Weather Dataset from 25 Indian Stations Across 18 States for Crop Stress Risk Analysis.](07_agriculture_environment/agrisense_weather/) | 130,615 rows · 19 columns | The description estimates 230,000 records. Use the delivered row count for coverage analysis. |
| [WAPPFRUIT—An Automatic System for Drip Irrigation in Orchards Based on Real-Time Soil Matric Potential Data](07_agriculture_environment/orchard_irrigation/) | 32 CSV and 24 XLSX files · Multiple tables | Read the included PDF documentation before combining station tables. |
| [Real Field Crop Image Dataset](07_agriculture_environment/tomato_field_images/) | 1,789 JPG and 17 PNG files · Image archive | Counts refer to file extensions. Verify mask and image relationships before training. |
| [Speech Dataset in Hindi Language](08_machine_learning/hindi_speech/) | 600 WAV files · 100 speakers reported | The archive includes one text file. Voice recordings remain private pending confirmation of consent for republication. |
| [AquaIntel: Multi-Sensor IoT Telemetry for Smart Water Management & Anomaly Detection](09_iot_big_data/aquaintel/) | 3,886 rows · 8 columns | The delivered headers match the published dictionary. |
| [IoT Sensor Node Data](09_iot_big_data/narrabri_soil/) | One pilot farm · 3 depths | The original Excel container passed its integrity check. Depth count comes from the record. |
| [Personalized Home Electricity price forecasting](10_time_series_analytics/household_bills/) | 70 billing rows · 14 columns | Sheet1 contains 40 rows of bills and Sheet2 contains 30. Each has 13 numeric monthly amounts and an account-like identifier. The source instructions describe 39 rows for Sheet1. Treat the workbook as private. |
| [Photovoltaic power and weather parameters](10_time_series_analytics/milan_solar/) | 525,601 rows · 7 columns | The semicolon-delimited CSV spans 1 January 2017 at 00:00 through 1 January 2018 at 00:00 inclusive. Exclude the final boundary timestamp when aggregating calendar year 2017. |
