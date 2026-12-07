# 🏥 Hospital Patient Flow & Discharge Operations Analytics

### End-to-End Healthcare Data Analytics Project

An end-to-end Healthcare Data Analytics project that analyzes patient admissions, bed management, patient flow, discharge operations, billing, and insurance information to identify meaningful operational patterns and support better hospital management decisions.

This project follows an analytics workflow using **Python for data preparation and processing, Claude MCP for AI-assisted workflow support, and Power BI for interactive dashboard reporting**.

---

# 📌 Project Overview

Hospital operations involve multiple interconnected activities, including patient registration, admissions, department allocation, bed management, discharge processing, billing, and insurance approvals.

Analyzing these activities together helps hospitals understand patient flow, monitor bed availability, identify discharge delays, and evaluate operational performance.

This project transforms synthetic hospital datasets into meaningful business insights. The analysis focuses on patient admissions, department performance, bed allocation, discharge delays, length of stay, billing activity, insurance approvals, and data quality.

---

# 🎯 Business Problem

Hospitals need to monitor patient admissions, bed availability, discharge processes, and billing operations efficiently.

Without a consolidated analytical view, it can be difficult to identify patient waiting times, bed allocation issues, discharge bottlenecks, and operational inefficiencies.

The business wants to answer:

- How many patients are admitted to the hospital?
- Which departments receive the highest number of admissions?
- How many beds are operational, allocated, and available?
- How long do patients wait for bed allocation?
- Which departments experience higher discharge delays?
- What are the major reasons behind delayed discharges?
- What is the typical patient length of stay?
- How many insurance approvals are pending?
- How does billing performance vary across departments?
- What data quality issues affect operational reporting?
- What actions can help improve patient flow and discharge efficiency?

### Main Business Question

> **How can hospital operational data be used to improve patient flow, manage bed availability, reduce discharge delays, and support better operational decision-making?**

---

# 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Data preparation, cleaning, validation, and analysis |
| Pandas | Data manipulation and transformation |
| Jupyter Notebook | Python workflow and analysis |
| Claude MCP | AI-assisted workflow support |
| Power BI | Interactive dashboard development |
| DAX | KPI and business calculations |
| Power Query | Data transformation and preparation |
| HTML | Standalone dashboard output |
| GitHub | Project documentation and portfolio delivery |

---

# 🔄 Project Workflow

```text
Raw Hospital Datasets
        ↓
Python Data Preparation & Analysis
        ↓
Processed Datasets
        ↓
Power BI Data Modeling
        ↓
DAX Measures & KPI Development
        ↓
Interactive Dashboard Development
        ↓
Business Insights & Recommended Actions
```

---

# 📊 Dataset Summary

The project uses eight synthetic datasets containing information related to patients, departments, doctors, beds, admissions, bed allocations, discharges, and billing.

### Key Data Areas

- Patient Information
- Department Details
- Doctor Information
- Bed Information
- Patient Admissions
- Bed Allocation Records
- Discharge Events
- Billing and Insurance Information

### Dataset Details

| Dataset | Description |
|---|---|
| patients | Patient master information |
| departments | Hospital department details |
| doctors | Doctor information |
| beds | Bed details and operational status |
| admissions | Patient admission records |
| bed_allocations | Bed assignment and release records |
| discharge_events | Discharge information and delay details |
| billing | Billing and insurance information |

The original CSV files are stored in the Raw Datasets folder, while Python-processed datasets are maintained separately in the Processed Data folder.

**Note:** All datasets are synthetic and created for learning and portfolio demonstration. No real patient information is used.

---

# 🐍 Data Preparation Using Python

Python and Pandas were used to explore and prepare hospital datasets before dashboard development.

### Activities Performed

- Loaded multiple CSV datasets using Pandas.
- Reviewed dataset structures and data types.
- Checked missing and duplicate records.
- Validated date and timestamp fields.
- Identified inconsistent and invalid records.
- Processed datasets for analytical reporting.
- Prepared separate processed datasets for Power BI.

The Python workflow is documented in `healthcare.ipynb`.

---

# 🤖 AI-Assisted Workflow Using Claude MCP

Claude MCP was used as part of the project workflow to support AI-assisted productivity and development activities.

It helped support the analytical workflow alongside Python and Power BI.

---

# 📊 Power BI Dashboard

The final Power BI report contains **five interactive dashboard pages** designed to provide a comprehensive view of hospital operations.

---

## 🏠 1. Hospital Executive Overview

Provides a high-level view of hospital activity and overall operational performance.

### Key KPIs

- Total Admissions: **6,000**
- Total Registered Patients: **3,500**
- Currently Admitted Patients: **362**
- Average Length of Stay: **36.14 Days**
- Total Billed Amount: **₹130.47 Million**
- Available Beds: **8**

### Analysis Areas

- Monthly Admission Trend
- Admissions by Department
- Admissions by Admission Type
- Department Contribution
- Monthly Billing Trend

![Hospital Executive Overview](01_Hospital_Executive_Overview.png)

---

## 🛏️ 2. Patient Flow & Bed Management

Provides insights into bed availability, allocation activity, and patient movement through the hospital.

### Key KPIs

- Total Beds: **250**
- Operational Beds: **250**
- Currently Allocated Beds: **242**
- Available Beds: **8**
- Total Bed Allocation Records: **6,000**
- Average Bed Allocation Duration: **81.3 Hours**
- Median Admission-to-Bed Allocation Time: **3.55 Hours**
- Allocations Over 30 Days: **1,995**

### Analysis Areas

- Bed Status Distribution
- Bed Type Distribution
- Department-wise Average Bed Allocation Duration
- Bed Allocation by Month
- Admission-to-Bed Waiting Analysis

![Patient Flow and Bed Management](02_Patient_Flow_and_Bed_Management.png)

**Note:** Total bed allocation records represent historical assignment events. Currently allocated beds represent distinct beds with open allocation records.

---

## 🏥 3. Discharge & Financial Performance

Focuses on discharge operations, discharge delays, length of stay, billing activity, and insurance approvals.

### Key KPIs

- Completed Discharges: **5,612**
- Delayed Discharges: **1,545**
- Delayed Discharge Rate: **27.5%**
- Median Length of Stay: **5.03 Days**
- Average Length of Stay: **36.14 Days**
- Average Bill Amount: **₹21,745.76**
- Total Billed Amount: **₹130.47 Million**
- Pending Insurance Approvals: **1,465**

### Analysis Areas

- Monthly Discharge Trend
- Discharge Delay by Reason
- Department-wise Discharge Performance
- Bills by Payment Status
- Billing by Department
- Insurance Approval Summary
- Discharge Trend by Payment Status

![Discharge and Financial Performance](03_Discharge_and_Financial_Performance.png)

**Note:** Total billed amount represents billing value, not confirmed money collected. The median length of stay is more representative because extreme values affect the average.

---

## 📈 4. Operational Performance & Data Quality

Provides insights into department-level operational performance, discharge bottlenecks, and data quality issues.

### Dashboard Slicers

- Admission Source
- Year_Month
- Department
- Admission Date

### Key KPIs

- Invalid Discharge Timestamps: **1,119**
- Invalid Timestamp Rate: **19.9%**
- Invalid Bed Allocation Duration: **1,119**
- Allocations Over 30 Days: **1,995**

### Analysis Areas

- Department Delay Comparison
- Doctor Performance Overview
- Discharge Delay Reason Analysis

![Operational Performance and Data Quality](04_Operational_Performance_and_Data_Quality.png)

This page helps identify operational areas that need further investigation and highlights data-quality concerns that may affect reporting accuracy.

---

## 💡 5. Business Insights & Recommendations

This page summarizes the major findings from all four analytical pages and translates the analysis into actionable recommendations.

### Key Business Insights

**1. Patient Admission Demand**

The dataset contains 6,000 admission records and 2,831 unique patients with admissions. A total of 1,775 patients are identified as repeat patients.

**2. Bed Availability**

Out of 250 operational beds, 242 distinct beds are currently allocated, leaving only 8 available beds in the current snapshot.

**3. Emergency Admissions**

Emergency admissions account for approximately 50.7% of total admissions, indicating a significant share of emergency-driven hospital activity.

**4. Discharge Delays**

Approximately 27.5% of completed discharges are classified as delayed, highlighting opportunities to review discharge workflows.

**5. Billing and Insurance Bottlenecks**

Billing and insurance-related reasons account for 654 delayed discharges, representing approximately 42.3% of delayed discharges.

**6. Departmental Performance**

Emergency, Pulmonology, and Neurology show comparatively higher discharge delay rates in the analysed data.

**7. Length of Stay**

The median length of stay is 5.03 days, while the average is 36.14 days. Extreme values affect the average, making the median a more representative measure of a typical stay.

**8. Data Quality**

The analysis identified 1,119 invalid discharge timestamps and 1,995 bed allocation intervals exceeding 30 days.

### Business Recommendations

**1. Improve Bed Capacity Management**

Monitor bed availability regularly and improve coordination between admission and discharge teams.

**2. Optimise Discharge Workflows**

Review discharge processes across doctors, nursing, billing, pharmacy, and insurance departments.

**3. Improve Billing and Insurance Coordination**

Start billing and insurance verification before expected discharge dates.

**4. Focus on Operational Bottlenecks**

Investigate departments with higher discharge delay rates.

**5. Improve Patient Flow**

Monitor admission-to-bed waiting time and bed allocation duration.

**6. Strengthen Data Quality**

Improve validation of discharge and bed allocation timestamps.

**7. Improve Financial Monitoring**

Track billed, collected, and outstanding amounts separately when payment data is available.

![Business Insights and Recommendations](05_Business_Insights_and_Recommendations.png)

---

# 📈 Key Results

| KPI | Result |
|---|---:|
| Total Admissions | 6,000 |
| Registered Patients | 3,500 |
| Unique Patients with Admissions | 2,831 |
| Repeat Patients | 1,775 |
| Currently Admitted Patients | 362 |
| Total Beds | 250 |
| Currently Allocated Beds | 242 |
| Available Beds | 8 |
| Completed Discharges | 5,612 |
| Delayed Discharges | 1,545 |
| Delayed Discharge Rate | 27.5% |
| Median Length of Stay | 5.03 Days |
| Total Billed Amount | ₹130.47 Million |
| Pending Insurance Approvals | 1,465 |
| Invalid Discharge Timestamps | 1,119 |

---

# 💡 Key Business Insights

- **High Patient Demand:** The dataset contains 6,000 admission records, indicating substantial patient activity.
- **Limited Bed Availability:** Only 8 out of 250 operational beds were available in the current snapshot.
- **Emergency-Driven Admissions:** Emergency admissions account for approximately 50.7% of total admissions.
- **Discharge Delays:** The delayed discharge rate is approximately 27.5%.
- **Billing and Insurance:** Billing and insurance-related reasons account for approximately 42.3% of delayed discharges.
- **Departmental Bottlenecks:** Emergency, Pulmonology, and Neurology show comparatively higher discharge delay rates.
- **Data Quality:** Invalid timestamps and unusually long allocation intervals require further validation.

> **Note:** These findings represent patterns in the available synthetic dataset. They do not establish direct cause-and-effect relationships or represent actual hospital performance.

---

# 💼 Business Recommendations

### 1. 🛏️ Improve Bed Availability Management

Monitor available beds regularly and coordinate admission and discharge activities to improve bed utilisation.

### 2. 🏥 Optimise Discharge Operations

Review coordination between doctors, nursing, billing, pharmacy, and insurance teams to identify avoidable delays.

### 3. 💳 Improve Billing and Insurance Processes

Start billing preparation and insurance verification before expected discharge dates.

### 4. 📊 Monitor Department Performance

Review departments with higher discharge delay rates and investigate their operational bottlenecks.

### 5. ⏱️ Improve Patient Flow

Monitor admission-to-bed waiting time and bed allocation duration to identify patient flow issues.

### 6. ✅ Strengthen Data Quality

Implement validation checks for missing dates, invalid timestamps, and unusually long allocation durations.

---

# 📊 Skills Demonstrated

### Python & Data Preparation

- Python
- Pandas
- Data Exploration
- Data Cleaning
- Data Transformation
- Data Validation
- Data Quality Checks

### Power BI

- Data Modeling
- DAX Measures
- Power Query
- KPI Development
- Interactive Dashboards
- Slicers and Filters
- Data Visualization
- Business Storytelling

### AI-Assisted Workflow

- Claude MCP
- AI-Assisted Productivity
- Workflow Support

### Business & Analytical Skills

- Business Problem Understanding
- Patient Admission Analysis
- Patient Flow Analysis
- Bed Management Analysis
- Discharge Delay Analysis
- Department Performance Analysis
- Billing and Insurance Analysis
- Business Insights
- Recommendations

---

# 📁 Repository Structure

```text
Hospital-Patient-Flow-and-Discharge-Operations-Analytics/
│
├── Dataset/
│   ├── Raw Datasets/
│   │   └── Original synthetic CSV datasets
│   │
│   └── Processed Data/
│       └── Python processed datasets
│
├── 01_Hospital_Executive_Overview.png
├── 02_Patient_Flow_and_Bed_Management.png
├── 03_Discharge_and_Financial_Performance.png
├── 04_Operational_Performance_and_Data_Quality.png
├── 05_Business_Insights_and_Recommendations.png
│
├── healthcare.ipynb
├── healthcare dashboard.pbix
├── HTML dashboard.html
├── Hospital_Patient_Flow_BRD.docx
└── README.md
```

---

# 🚀 How to Run the Project

## Step 1 — Review the Datasets

The project contains original synthetic datasets and processed datasets.

```text
Dataset/
├── Raw Datasets/
└── Processed Data/
```

The processed datasets are prepared for Power BI reporting.

---

## Step 2 — Run Python Data Preparation

Install the required Python package:

```bash
pip install pandas
```

Open and run:

```text
healthcare.ipynb
```

The notebook contains the Python workflow for exploring, validating, and processing the datasets.

---

## Step 3 — Open the Power BI Dashboard

Open:

```text
healthcare dashboard.pbix
```

1. Update the data source paths if required.
2. Refresh the datasets.
3. Explore the five dashboard pages.
4. Use the available slicers to analyse hospital operations.

---

## Step 4 — View the HTML Dashboard

Open:

```text
HTML dashboard.html
```

Use a web browser to view the HTML dashboard output.

---

# 📚 Project Documentation

### 📄 Business Requirements Document (BRD)

Documents the business background, problem statement, project objectives, stakeholders, functional requirements, KPIs, business rules, and project scope.

---

# 🔮 Future Improvements

Possible future enhancements include:

- Adding historical bed occupancy analysis.
- Developing patient admission demand forecasting.
- Improving bed availability forecasting.
- Performing deeper discharge bottleneck analysis.
- Implementing automated data-quality monitoring.
- Integrating billing collection and outstanding balance information.
- Adding regularly refreshed hospital operational data.
- Developing department-level performance scorecards.

---

# 👨‍💻 Developed By

**Anil Kumar**

Data Analytics | Python | SQL | Power BI | Excel

GitHub: https://github.com/thandaanil987

LinkedIn: https://linkedin.com/in/thanda-anil-kumar-5817172a5

---

# ⭐ Project Summary

This project demonstrates an end-to-end Healthcare Data Analytics workflow by transforming raw synthetic hospital data into meaningful operational insights.

**Python → Processed Data → Claude MCP-Assisted Workflow → Power BI → Business Insights → Recommendations**

The project focuses on patient admissions, bed management, patient flow, discharge operations, billing, and data quality to demonstrate how analytics can support better hospital operational decision-making.

**Disclaimer:** This is an independent portfolio project developed using synthetic data for learning and demonstration purposes. It does not represent actual hospital performance and must not be used for clinical or real-world hospital management decisions.
