# Patient Waiting List Analytics Dashboard

End-to-end Power BI project to analyze and monitor hospital patient waiting lists for **Inpatient, Outpatient, and Day Case** categories between **2018–2021**.  
The dashboard helps hospital management track backlog, understand trends, and take data-driven actions to improve patient access to care. [file:5]

---

## 📌 Project Objectives

- Track current status of the **patient waiting list** across all case types. [file:5]  
- Analyze **historical monthly trends** in waiting lists for Inpatient, Outpatient, and Day Case categories. [file:5]  
- Perform **specialty-level and age-profile analysis** to identify pressure points and vulnerable groups. [file:5]  

---

## 📊 Data Scope & Sources

- **Time period:** 2018–2021. [file:5]  
- **Grain:** One row per patient per snapshot date (archive date).  
- **Key dimensions:**  
  - Case_Type (Inpatient, Day Case, Outpatient)  
  - Specialty_Name (e.g., Paediatric ENT, Orthopaedics, Dermatology)  
  - Age_Profile (0–15, 16–64, 65+)  
  - Time_Bands (0–3, 3–6, 6–9, 9–12, 12–15, 15–18, 18+ months)  
- **Key measures:**  
  - Total Waiting List  
  - Average Waiting List  
  - Median Waiting List  
  - Latest Month Waiting List  
  - Previous Year Latest Month for YoY comparison  

Replace the `data` folder paths with your actual CSV/Excel files.

---

## 📐 Metrics & Visuals

The dashboard currently includes:

- **KPI Cards**  
  - Latest Month Waiting List (All Cases)  
  - Previous Year Latest Month Waiting List (All Cases)  

- **Donut / Pie Chart**  
  - Waiting List distribution by **Case_Type**.  

- **Stacked Column Chart**  
  - Average / Median Waiting List by **Time_Bands** and **Age_Profile**.  

- **Line Charts**  
  - Trend of total waiting list by **Archive_Date** for each Case_Type.  

- **Table / Matrix**  
  - Specialty-wise average waiting list with conditional formatting to highlight pressure specialties.  

These visuals are derived from the same style of exploratory and summary analysis as the vendor performance report. [file:5]

---

## 🛠 Tech Stack

- **Power BI Desktop** for data modeling and visualization.  
- **Power Query** for data cleaning and transformation.  
- **DAX** for calculated measures and time-intelligence logic.  
- **Excel/CSV** as data source (can be replaced with SQL Server or other DB).  

---

## 📁 Repository Structure

```bash
.
├── data/
│   ├── patient_waitlist_raw.csv
│   └── patient_waitlist_model.csv
├── pbix/
│   └── Patient_Waiting_List_Dashboard.pbix
├── docs/
│   └── Patient-Waiting-List-Report.pdf
├── images/
│   ├── summary_page.png
│   └── detail_page.png
└── README.md
