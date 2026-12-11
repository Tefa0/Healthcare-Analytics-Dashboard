# 🏥 Healthcare Analytics Dashboard (Power BI)

An end-to-end healthcare analytics project: raw hospital admissions data was cleaned and modeled, then visualized in an interactive multi-page **Power BI** report covering overall performance, patient demographics, hospital operations, and financials.

---

## 📌 Project Overview

| Item | Details |
|------|---------|
| **Domain** | Healthcare / Hospital Management |
| **Records** | 55,500 admissions |
| **Period** | May 2019 – May 2024 |
| **Tools** | Excel (Power Query), Power BI, DAX |
| **Dashboard pages** | Home, Overview, Patients, Hospitals, Finance |

**Goal:** turn raw admission records into clear answers for questions like:
- How many patients are admitted, and how does it change by month/season?
- Who are the patients (age, gender, conditions, medications, test results)?
- Which hospitals generate the most revenue and admissions?
- How do insurance provider, length of stay, and admission type affect billing?

---

## 📂 Repository Structure

```
├── README.md
├── LICENSE
├── data/
│   └── healthcare_dataset.xlsx
├── dashboard/
│   └── Healthcare_Dashboard.pbix      # add your Power BI file here
└── images/
    ├── overview.png
    ├── patient.png
    ├── Hospital.png
    └── Finance.png
```

---

## 🗃️ Dataset

**File:** `data/healthcare_dataset.xlsx` — 55,500 rows × 15 columns.

| Column | Description |
|--------|-------------|
| Name | Patient name |
| Age | Patient age |
| Gender | Male / Female |
| Blood Type | A+, A-, B+, B-, AB+, AB-, O+, O- |
| Medical Condition | Arthritis, Asthma, Cancer, Diabetes, Hypertension, Obesity |
| Date of Admission | Admission date |
| Doctor | Attending doctor |
| Hospital | Hospital name |
| Insurance Provider | Aetna, Blue Cross, Cigna, Medicare, UnitedHealthcare |
| Billing Amount | Amount billed for the admission |
| Room Number | Assigned room |
| Admission Type | Elective, Emergency, Urgent |
| Discharge Date | Discharge date |
| Medication | Aspirin, Ibuprofen, Lipitor, Paracetamol, Penicillin |
| Test Results | Normal, Abnormal, Inconclusive |

> ⚠️ The data is **synthetic / for educational purposes** and does not contain real patient information.

---

## 🧹 Data Preparation (Power Query)

- Standardized text formatting (e.g. inconsistent name casing like `DaNnY sMitH` → `Danny Smith`)
- Removed duplicate records
- Handled invalid values (e.g. negative billing amounts)
- Fixed data types (dates, numbers, text)
- Created calculated fields: **Length of Stay (LOS)**, **LOS Category** (Short 1–7 / Medium 8–15 / Long 16+ days), **Age Group** (Young Adults ≤34 / Middle-aged 35–64 / Seniors 65+), **Season**

---

## 📊 Dashboard Pages

### 1. Overview
KPIs: total patients, total doctors, total revenue (**1.42bn**), average billing (**25.54K**).
Visuals: admission trend by month, billing by insurance provider, medical condition counts, patient gender split.

![Overview](images/overview.png)

### 2. Patients
KPIs: average age (51.54), senior 65+ share (30.79%), average LOS (15.51 days), top condition (Arthritis), repeat patients (24.21%), top blood type (A-).
Visuals: age groups, gender split, most prescribed medications, test results, medication by age group, abnormal results per condition.

![Patients](images/patient.png)

### 3. Hospitals
KPIs: number of hospitals, rooms, doctors, average admissions per hospital, average revenue per hospital.
Visuals: top 5 hospitals by revenue / admissions / patients / rooms, revenue share and patients by season.

![Hospitals](images/Hospital.png)

### 4. Finance
KPIs: total revenue, average monthly revenue (118.13M), average / highest / lowest bill, revenue per day of stay.
Visuals: revenue by insurance provider, LOS vs billing, YoY revenue %, revenue by medical condition, revenue by admission type, monthly revenue trend.

![Finance](images/Finance.png)

---

## 🔍 Key Insights

- Total revenue across the period is **~1.42bn**, with an average bill of **~25.5K**.
- Revenue is split almost evenly across **Elective (33.7%)**, **Urgent (33.4%)** and **Emergency (32.9%)** admissions.
- Admissions peak in **July–August** and dip in **February**.
- **Arthritis** is the most common condition; the gender split is almost 50/50.
- **Seniors (65+)** make up ~31% of patients; **middle-aged** patients are the largest group (~44%).
- YoY revenue appears to drop in 2019 and 2024 because those are **partial years** in the data.

---

## 🛠️ How to Use

1. Clone the repo:
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   ```
2. Open `dashboard/Healthcare_Dashboard.pbix` in **Power BI Desktop**.
3. If prompted, update the data source path to `data/healthcare_dataset.xlsx` (*Transform data → Data source settings*).
4. Click **Refresh** and explore the report pages using the navigation buttons.

---

## 👤 Author

**Mostafa**
Data Analyst | Excel · Power Query · Power BI · Python · SQL
📍 Cairo, Egypt
🔗 LinkedIn: `<add your link>` · 📧 Email: `<add your email>`

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
