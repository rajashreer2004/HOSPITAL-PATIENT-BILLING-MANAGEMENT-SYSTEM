
<h1 style="font-size:28px; color:#17365D;">
```
🏥 Hospital Patient & Billing Management
```{=html}
</h1>
```
`<strong>`{=html}Advanced Excel · Data Analytics · Interactive
Dashboard`</strong>`{=html}

```{=html}
<p>
```
An Excel-based solution for analysing hospital billing, revenue,
collections, and patient records.
```{=html}
</p>
```
:::

------------------------------------------------------------------------

## 📊 Project at a Glance

  -----------------------------------------------------------------------
  Item                                Details
  ----------------------------------- -----------------------------------
  Project type                        Advanced Microsoft Excel

  Dataset                             492 billing records

  Main tools                          Excel 365, Power Query,
                                      PivotTables, PivotCharts

  Dashboard                           8 KPI cards, 4 PivotCharts, 5
                                      slicers

  Analysis                            Billing, revenue, collections,
                                      balances, and payment status
  -----------------------------------------------------------------------

## 🖼️ Dashboard Preview


<p align="center">
```
`<img width="760" alt="Hospital billing dashboard showing KPI cards and charts" src="<img width="988" height="672" alt="Screenshot 2026-12-11 221309" src="https://github.com/user-attachments/assets/4506e48f-d8ac-471d-a521-8c159152e68a" />
https://github.com/user-attachments/assets/37be409b-3cb1-441b-9f1a-2ccd92663c62" />`{=html}
```{=html}
</p>
```
```{=html}
<p align="center">
```
`<img width="850" alt="Hospital billing dashboard analysis view" src="<img width="1367" height="497" alt="Screenshot 2026-12-11 221201" src="https://github.com/user-attachments/assets/05fa59fc-1718-416d-ba16-742fdefc826e" />
" />`{=html}
```{=html}
</p>
```
## ✨ Key Features

  -----------------------------------------------------------------------
  Feature                             Description
  ----------------------------------- -----------------------------------
  Data cleaning                       Clean and merge billing, patient,
                                      doctor, and service data using
                                      Power Query.

  Billing analysis                    Calculate gross amounts, discounts,
                                      net bills, payments, balances, and
                                      payment status.

  KPI dashboard                       Monitor billing records, unique
                                      patients, net revenue, collections,
                                      outstanding balance, average bill,
                                      median bill, and collection rate.

  Interactive charts                  Compare department revenue and
                                      collections, doctor revenue,
                                      service revenue, and payment
                                      status.

  Slicers                             Filter by department, doctor,
                                      payment status, payment method, and
                                      billing month.

  Statistical analysis                Summarise billing data using
                                      descriptive statistics.

  Duplicate checking                  Use the `Remove Duplicates` macro
                                      as part of the raw billing
                                      data-cleaning process.
  -----------------------------------------------------------------------

## 🧰 Tools Used

-   **Microsoft Excel 365** -- workbook, formulas, PivotTables, charts,
    and dashboard.
-   **Power Query** -- cleaning, transforming, and merging source
    tables.
-   **Excel formulas** -- billing calculations and KPI measures.
-   **VBA macro** -- duplicate-removal workflow.
-   **GitHub** -- project files and documentation.

## 🔄 Project Workflow


flowchart LR
    A[Raw Billing and Reference Data] --> B[Power Query Cleaning]
    B --> C[Merge Patient, Doctor and Service Data]
    C --> D[Calculated Billing Fields]
    D --> E[PivotTables and Statistical Analysis]
    E --> F[Interactive Dashboard]
```

## 🧮 Main Billing Calculations

  Field             Calculation
  ----------------- ------------------------------------------
  Gross Amount      Quantity × Unit Price
  Discount Amount   Gross Amount × Discount Percentage
  Net Bill          Gross Amount − Discount Amount
  Balance           Net Bill − Amount Paid
  Collection Rate   Total Amount Paid ÷ Total Net Bill × 100

## 📈 Dashboard Components

**KPI cards** - Total Billing Records - Unique Patients - Net Revenue -
Total Collection - Outstanding Balance - Average Bill - Median Bill -
Collection Rate

**PivotCharts** 1. Department Revenue & Collection 2. Doctor-wise
Revenue 3. Service-wise Revenue 4. Payment Status Breakdown

**Slicers** - Department - Doctor - Payment Status - Payment Method -
Billing Month

## 📁 Workbook Contents

  Worksheet                      Purpose
  ------------------------------ ---------------------------------------------
  `Raw_Billing`                  Original billing transactions
  `CleanBilling`                 Cleaned billing data
  `Raw_Patients`                 Patient reference data
  `Raw_Doctors`                  Doctor reference data
  `Raw_Services`                 Service reference data
  `CleanDoctors`                 Cleaned doctor reference data
  `Hospital_Complete_Data (2)`   Merged dataset used for analysis
  `Pivot_Analysis`               PivotTables for grouped analysis
  `KPI_Analysis`                 KPI calculations and supporting PivotTables
  `Statistical_Analysis`         Descriptive statistical measures
  `Dashboard`                    KPI cards, PivotCharts, and slicers

## 🚀 How to Use

1.  Download or clone this repository.
2.  Open the Excel workbook in **Microsoft Excel desktop**.
3.  Select **Data → Refresh All**.
4.  Clear any existing slicer selections to view the full dataset.
5.  Open the **Dashboard** sheet.
6.  Use the slicers to explore the billing data and charts.

## ⚠️ Notes and Limitations

-   Refresh the workbook and verify PivotTable results before using
    dashboard figures in a final submission.
-   The median and collection-rate calculations may show overall rather
    than slicer-filtered results.
-   Some blank or unmatched source values may remain and should be
    reviewed.
-   The supplied `.xlsx` file does not contain embedded VBA code.
    Include an `.xlsm` workbook or exported `.bas` module separately if
    the macro is required for evaluation.
-   This is an academic Excel project, not a live hospital information
    or payment-processing system.
-   Only publish datasets that you are permitted to share. Do not upload
    identifiable patient information to a public repository.

## 📂 Repository Structure

``` text
Hospital-Patient-Billing-Management/
├── Excel/
│   └── Final_Workbook.xlsx
├── Dataset/
│   └── Approved_Datasets/
├── Screenshots/
│   ├── Dashboard.png
│   ├── Dashboard_Charts.png
│   └── Statistical_Analysis.png
├── Macros/
│   └── RemoveDuplicates.bas
├── Documentation/
│   ├── Project_Report.docx
│   └── Project_Report.pdf
└── README.md
```

## 👤 Project Details

-   **Student:** \[Your Name\]
-   **Course / Programme:** \[Your Course\]
-   **Institution:** \[Your Institution\]
-   **GitHub Repository:** \[Repository URL\]

------------------------------------------------------------------------

::: {align="center"}
`<sub>`{=html}Hospital Patient & Billing Management · Advanced Excel
Project`</sub>`{=html}
:::
