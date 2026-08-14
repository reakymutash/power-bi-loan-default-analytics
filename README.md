#  Power BI Loan Default & Financial Risk Analytics Dashboard

##  Overview
This repository contains a 3-page **Power BI Loan Default Analytics Dashboard** designed to help financial institutions and risk assessment teams evaluate default drivers, credit scoring models, borrower demographic profiles, and year-over-year financial performance.

---

##  Dashboard Pages & Visualizations

###  Page 1: Loan Default & Overview
<img width="1919" height="881" alt="image" src="https://github.com/user-attachments/assets/6791418b-12bb-4d8c-bb1a-b7ed89d777ed" />

* **Loan Amount by Purpose:** Line chart mapping portfolio distribution across categories (*Home, Business, Education, Auto, Other*).
* **Average Income by Employment Type:** Breakdown comparing average income levels across employment tiers (*Full-time, Self-employed, Part-time, Unemployed*).
* **Default Rate (%) by Employment Type:** Evaluates default probabilities, showing higher risk among *Unemployed* (3.39%) and *Part-time* workers compared to *Full-time* staff (2.36%).
* **Average Loan Amount by Age Group:** Analysis tracking borrowing volumes across life stages (*Adults, Middle-Age Adults, Senior Citizens, Teens*).
* **Default Rate (%) by Year:** Historical trend analysis tracking annual default percentages from 2013 to 2018.

---

###  Page 2: Applicant Demographic & Financial Profile
<img width="1919" height="884" alt="image" src="https://github.com/user-attachments/assets/f760ed11-699e-4148-9054-a9ce702a52f9" />

* **Median Loan Amount by Credit Score Category:** Analyzes loan volume allocation across risk bands (*Low, Medium, Very Low, High*).
* **Average Loan Amount (High Credit) by Age & Marital Status:** Donut chart evaluating high-credit applicants segmented by relationship status (*Single, Married, Divorced*) and age brackets.
* **Total Loan Volume by Credit Score Bins:** Area chart highlighting capital exposure across credit score segments.
* **Middle Age Adult Loans by Mortgage & Dependents:** Clustered column chart measuring impact of family dependents on financial commitments.
* **Number of Loans by Education Type:** Borrower segmentation by education level (*Bachelor's, High School, Master's, PhD*).

---

###  Page 3: Financial Risk Metrics
<img width="1919" height="884" alt="image" src="https://github.com/user-attachments/assets/f8c3962c-ea2b-4e0b-8d5e-6cc83d157ac4" />

* **YOY Loan Amount Change by Year:** Tracks total capital issuance growth across historical years.
* **YOY Default Loans Change by Year:** Area chart analyzing net default rate shifts year-over-year.
* **YTD Loan Amount by Credit Score & Marital Status:** Flow/Sankey chart mapping marital status distributions across credit risk bins.
* **Decomposition Tree (Risk Flow):** AI-driven drill-down tree breaking down **Sum of Loan Amount (32.58bn)** across *Income Brackets* (*High, Medium, Low*) down to specific *Employment Types*.

---

##  Tools & Technologies Used
* **Business Intelligence:** Power BI Desktop
* **Data Analytics:** DAX (Data Analysis Expressions) for Default % and YoY metrics
* **Data Transformation:** Power Query ETL
* **AI Visuals:** Decomposition Tree, Flow Breakdown

---

##  Repository Structure
```text
├── Loan_default.pbix            # Core Power BI dashboard file
├── Data/                        # Source datasets (CSV / Database)
└── README.md                    # Project documentation
