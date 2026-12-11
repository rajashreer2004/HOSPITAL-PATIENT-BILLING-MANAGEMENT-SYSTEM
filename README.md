<div align="center">
🏥 Hospital Patient & Billing Management
Advanced Excel • Data Analytics • Interactive Dashboard



An Excel-based solution for analysing hospital billing, revenue, collections and patient records.
</div>📊 Project at a glance
Billing records	Data fields	KPI metrics	PivotCharts	Slicers
492	26	8	4	5


🖼️ Dashboard preview
<img width="988" height="672" alt="Screenshot 2026-12-11 221309" src="https://github.com/user-attachments/assets/37be409b-3cb1-441b-9f1a-2ccd92663c62" />

<img width="1367" height="497" alt="Screenshot 2026-12-11 221201" src="https://github.com/user-attachments/assets/3fae65ea-c5d6-4e67-9721-01dee76af9c9" />


✨ Key features
Feature	Description
Data cleaning	Clean and merge billing, patient, doctor and service data using Power Query.
Billing analysis	Calculate net bills, payments, balances and payment status.
KPI dashboard	Monitor bills, unique patients, net revenue, collections, outstanding balance, average bill, median bill and collection rate.
Interactive charts	Compare department revenue and collections, doctor revenue, service revenue and payment status.
Slicers	Filter by department, doctor, payment status, payment method and billing month.
Statistics	Summarise billing data using descriptive statistics.


🔄 Project workflow
```mermaid
flowchart LR
    A[Raw data] --> B[Power Query]
    B --> C[Cleaned data]
    C --> D[Pivot analysis]
    D --> E[Dashboard]
```
📁 Repository structure
├── Excel/          # Final workbook
├── Dataset/        # Approved source data
├── Screenshots/    # Dashboard and analysis screenshots
├── Macros/         # VBA file, if applicable
├── Documentation/  # Project report
└── README.md
🚀 How to use
1. Download the workbook and open it in Microsoft Excel desktop.
2. Select Data → Refresh All and clear any existing slicer filters.
3. Open the Dashboard sheet and explore the charts and KPIs.
The median and collection-rate formulas may show overall rather than filtered figures. Verify the results after refreshing. The supplied .xlsx does not contain embedded VBA; include an .xlsm or .bas file separately if required.



<div align="center">Advanced Excel Academic Project

For educational and analytical purposes.
</div><!-- Before publishing, verify that the dataset and screenshots contain no confidential or personally identifiable patient information and that public sharing is a
