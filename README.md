# Deviation & CAPA Tracking Dashboard (QA Analytics)

## 📌 Project Overview
This project focuses on analyzing Quality Assurance (QA) deviation and CAPA data using Power BI.  
The objective is to simulate a real-world QA reporting dashboard that tracks deviation trends, severity, compliance impact, closure efficiency, and CAPA dependency.

The dashboard is designed to reflect how deviation and CAPA data are reviewed during quality management and compliance monitoring.

---

## 🎯 Objectives
- Track total, open, and overdue deviations
- Analyze deviations by department, type, and category
- Assess impact and severity of deviations
- Monitor deviation closure timelines 
- Evaluate CAPA requirements linked to deviations
- Identify patterns and trends in deviation reporting

---

## 🗂 Dataset Description
The dataset consists of two linked tables:

### 1. Deviation Data
Key fields include:
- Deviation ID  
- Date Reported  
- Department  
- Deviation Type  
- Deviation Category  
- Deviation Summary  
- Root Cause Analysis  
- Impact (Major / Minor)  
- CAPA Required (Yes / No)  
- Deviation Status (Open / Closed)  
- Expected Closure Date  
- Actual Closure Date  
- Days to Close  
- Overdue (Yes / No)

### 2. CAPA Data
- CAPA ID  
- Linked Deviation ID  
- CAPA Description  
- CAPA Status  
- CAPA Initiation Date  
- CAPA Closure Date  

A one-to-many relationship is established between Deviation ID and CAPA records.

---

## 📊 Dashboard Features
- KPI cards for total deviations, open deviations, overdue deviations, and average closure time
- Department-wise deviation analysis
- Severity and impact-based deviation classification
- CAPA status overview
- Deviation trend analysis over time
- Overdue deviation tracking table
- Interactive slicers for department, status, category, and date

---

## 🔍 Key Insights
- Deviations requiring CAPA are predominantly major and high-impact in nature
- A significant proportion of deviations directly impact compliance
- Deviation reporting follows a consistent daily pattern, indicating stable operations
- Overdue deviations highlight potential closure efficiency gaps

---

## 🛠 Tools & Technologies
- Microsoft Excel (dummy data creation)
- Power BI Desktop
- Data modeling and visualization

---

## 📁 Repository Contents
- `/data` – Excel files containing deviation and CAPA data
- `/dashboard` – Power BI (.pbix) dashboard file
- `README.md` – Project documentation

---

## ⚠️ Notes
- This project uses dummy data created for learning and demonstration purposes.
- The structure and analysis approach are aligned with common QA and compliance reporting practices.

---

## 📌 Author
Aanya Ahluwalia
