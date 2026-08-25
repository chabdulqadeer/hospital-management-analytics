# 🏥 Hospital Management Data Analysis & Business Intelligence

## 📌 Project Overview

This project analyzes a Hospital Management dataset to identify important patterns in:

- Patient demographics
- Hospital admissions
- Department workload
- Doctor workload
- Treatment utilization
- Treatment costs
- Billing
- Room utilization
- Operational efficiency
- Management decision-making

The project follows an end-to-end data analytics workflow using **Python, SQL, Power BI, and Git/Git Bash**.

The primary objective was not simply to describe the dataset, but to investigate the data and convert the findings into **actionable business insights for hospital management**.

---

# 🎯 Business Objective

The main objective of this project is to investigate hospital operations and financial activity and answer questions such as:

- How is hospital workload distributed across departments?
- Which departments handle the highest number of admissions?
- How does doctor workload vary between departments?
- Which treatment types are most frequently used?
- Which treatment types have the highest average cost?
- Which departments have the highest treatment expenditure?
- Does higher patient/admission volume correspond to higher treatment costs?
- Where should hospital management focus its attention?
- What operational and financial areas require further investigation?

---

# 📊 Dataset

The project uses a **Hospital Management Dataset** containing information related to:

- Patients
- Doctors
- Departments
- Admissions
- Treatments
- Billing
- Calendar/date information

The analysis was performed using the fields available in the dataset. Where a requested field did not exist, the analysis was not artificially created or assumed.

For example, the dataset does **not contain an `Admission_Type` field**, so the Admission Type analysis was excluded rather than inventing a new field.

---

# 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning, EDA and analytical investigation |
| Pandas | Data manipulation and aggregation |
| NumPy | Numerical analysis |
| Matplotlib | Data visualization |
| SQL | Structured data investigation |
| Power BI | Interactive dashboards and business visualization |
| Git | Version control |
| Git Bash | Project tracking and commits |
| GitHub | Portfolio and project repository |

---

# 🔍 Project Methodology

The project was completed through a structured multi-day analytical workflow.

## Day 1 — Data Quality & Dataset Understanding

The first stage focused on understanding the dataset and checking data quality.

Activities included:

- Dataset structure inspection
- Table/column identification
- Data types
- Missing-value investigation
- Duplicate investigation
- Data consistency
- Relationship understanding
- Identification of potential financial, operational and patient-related fields

### Objective

To establish whether the dataset was suitable for further analysis and understand how the different tables were connected.

---

# Day 2 — Hospital Operations Analysis

The second stage focused on hospital operations and patient activity.

Analysis included:

- Patient demographics
- Gender distribution
- Blood group distribution
- Room type
- Department workload
- Doctor distribution
- Admission activity
- Department-level workload

### Key analytical question

> Is hospital workload evenly distributed across departments?

The analysis showed that workload is not evenly distributed across departments.

For example, Oncology had the highest admission volume, while workload per doctor could differ from total department workload.

This distinction became important later in the project:

> **Total workload and workload per doctor are not the same thing.**

---

# Day 3 — Financial & Cost Analysis

The third stage focused on hospital financial activity.

Analysis included:

- Treatment cost
- Medicine cost
- Laboratory cost
- Total treatment cost
- Billing
- Department-level cost
- Average treatment cost
- Length of stay and cost relationships

The analysis investigated whether higher hospital activity was associated with higher financial expenditure.

---

# Day 4 — Patient & Clinical Profile Analysis

Day 4 focused on deeper patient and clinical analysis.

Areas investigated included:

### Patient demographics

- Age
- Age groups
- Gender
- Blood group

### Hospital utilization

- Admissions by age group
- Admissions per patient
- Gender utilization
- Blood group utilization

### Department workload

- Admissions by department
- Number of doctors
- Admissions per doctor

### Doctor specialization

- Admissions by specialization
- Workload comparisons

### Treatment analysis

- Treatment types
- Treatment frequency
- Average treatment cost
- Medicine cost
- Lab cost
- Total treatment cost

### Clinical cost investigation

The analysis compared:

- Department volume
- Average treatment cost
- Total treatment expenditure
- Treatment frequency
- Treatment cost

---

# Day 5 — Key Drivers & Management Analysis

Day 5 connected the findings from the previous analytical stages.

The focus shifted from:

> "What does the dataset contain?"

to:

> "What should management pay attention to?"

## Department Performance

The analysis compared:

- Admissions
- Number of doctors
- Admissions per doctor
- Total treatment cost
- Average treatment cost
- Total bill amount
- Average bill amount

---

## Treatment Frequency vs Cost

Treatment types were compared based on:

- Number of treatments
- Average treatment cost
- Medicine cost
- Laboratory cost
- Average total cost

An important finding was that:

> **The most frequently used treatment is not necessarily the treatment with the highest average cost.**

This distinction helps management separate **treatment volume** from **treatment cost intensity**.

---

## Department × Treatment Type

The analysis investigated treatment patterns within departments.

This was used to identify combinations of:

- Department
- Treatment type
- Treatment frequency
- Treatment cost

---

## Length of Stay × Cost

The project also examined the relationship between:

- Length of stay
- Number of admissions
- Average treatment cost
- Average total cost
- Average bill

The purpose was to investigate whether longer stays were associated with higher costs.

---

## Room Type × Cost

Room types were analyzed using:

- Admission volume
- Average treatment cost
- Average total bill

This helped investigate whether room utilization was associated with different financial patterns.

---

# 📌 Important Data Limitation

The dataset does **not contain an `Admission_Type` field**.

Therefore, the planned Admission Type analysis was skipped rather than creating an artificial field.

This is an important part of the analytical process:

> **Analysis should be based on fields actually available in the dataset.**

---

# 📈 Power BI Dashboard

The final stage of the project uses Power BI to convert the analytical results into an interactive management dashboard.

The planned dashboard structure includes:

## Page 1 — Executive Overview

Key Performance Indicators:

- Total Patients
- Total Admissions
- Total Doctors
- Total Treatment Cost
- Total Bill Amount
- Average Treatment Cost

Main visuals:

- Admissions by Department
- Treatment Cost by Department

### Business question

> How large is the hospital operation and where is workload/cost concentrated?

---

## Page 2 — Hospital Operations

Planned visuals include:

- Admissions by Department
- Admissions per Doctor
- Room Type Distribution
- Monthly Admissions

### Business question

> How is hospital workload distributed across departments and resources?

---

## Page 3 — Financial & Treatment Analysis

Planned visuals include:

- Treatment Cost by Department
- Average Treatment Cost by Department
- Treatment Type vs Average Cost
- Treatment Frequency

### Business question

> Which areas generate the greatest treatment cost, and is cost driven by treatment frequency or treatment intensity?

---

## Page 4 — Patient & Clinical Analysis

Planned visuals include:

- Patients by Age Group
- Patients by Gender
- Patients by Blood Group
- Treatment Type Distribution
- Age Group vs Admissions

### Business question

> Who are the patients and how does patient composition relate to hospital utilization?

---

## Page 5 — Management Insights

The final page focuses on:

- Key findings
- Business implications
- Management recommendations

The purpose is to answer:

> **What did the analysis discover and what should management investigate?**

---

# ⭐ Key Findings

The project identified several important patterns.

## 1. Department workload is not evenly distributed

Some departments handle substantially more admissions than others.

Oncology was identified as the department with the highest admission volume.

However, the department with the highest total workload is not necessarily the department with the highest workload **per doctor**.

---

## 2. Workload per doctor is an important management metric

Admissions per doctor were calculated to understand workload intensity.

This revealed that department-level admission volume and individual doctor workload can tell different stories.

Therefore:

> Management should consider both total admissions and admissions per doctor when evaluating resource allocation.

---

## 3. Treatment frequency and treatment cost are different

The most frequently used treatment type was not necessarily the treatment with the highest average total cost.

This demonstrates that:

> **High treatment volume does not automatically mean high cost per treatment.**

Management should therefore monitor both treatment frequency and treatment intensity.

---

## 4. Oncology has a significant workload and financial impact

Oncology was identified as having the highest admission volume and highest total treatment expenditure in the analysis.

This makes it an important area for management investigation.

However, the conclusion should be interpreted as a **data-driven investigation priority**, not as evidence that the department is inefficient.

---

## 5. Some departments have high average treatment costs

The analysis identified differences in average treatment cost between departments.

Departments with unusually high average costs can be investigated further to understand:

- Treatment mix
- Resource utilization
- Medicine costs
- Laboratory costs
- Length of stay
- Other operational factors

---

# 💡 Management Recommendations

Based on the analysis, the following recommendations are proposed.

## 1. Review Resource Allocation

Management should investigate departments with high admissions-per-doctor ratios to determine whether staffing and workload are appropriately balanced.

---

## 2. Monitor High-Cost Departments

Departments with high average treatment costs should be investigated to understand the underlying cost structure.

---

## 3. Monitor High-Cost Treatment Types

Treatment types with high average total costs should be monitored separately from high-frequency treatments.

---

## 4. Analyze Treatment Mix

Management should investigate which treatments are driving expenditure within high-volume departments.

---

## 5. Use Data for Resource Planning

Hospital management can use admission volume, doctor workload, treatment cost and billing information together to improve resource allocation and operational planning.

---

# ⚠️ Analytical Limitations

This project is based on the available fields in the Hospital Management dataset.

Important limitations include:

- The dataset does not contain every possible clinical or operational variable.
- The dataset does not contain an `Admission_Type` field.
- Observed relationships should not automatically be interpreted as causal relationships.
- High cost does not automatically mean poor performance.
- High workload does not automatically mean inadequate staffing.
- The analysis identifies areas for investigation rather than proving operational failure.
- Additional clinical and operational data would be required for deeper conclusions.

---

# 📁 Repository Structure

Recommended GitHub repository structure:

```text
hospital-management-analysis/
│
├── data/
│   └── README.md
│
├── notebooks/
│   ├── day1_data_quality.ipynb
│   ├── day2_operations.ipynb
│   ├── day3_financial_analysis.ipynb
│   ├── day4_clinical_analysis.ipynb
│   └── day5_management_analysis.ipynb
│
├── sql/
│   ├── day2_operations.sql
│   ├── day3_financial_analysis.sql
│   └── day5_management_analysis.sql
│
├── powerbi/
│   └── hospital_management_dashboard.pbix
│
├── reports/
│   ├── day1_report.pdf
│   ├── day2_report.pdf
│   ├── day3_report.pdf
│   ├── day4_report.pdf
│   ├── day5_report.pdf
│   └── final_report.pdf
│
├── images/
│   └── dashboard screenshots
│
├── README.md
└── .gitignore