# GST ITC Reconciliation Automation Tool

A standalone desktop application that automates **Tally Purchase Register vs. GSTR-2B reconciliation** for GST Input Tax Credit (ITC) verification. It replaces hours of manual VLOOKUP-based matching with a one-click process that reconciles **5,000+ invoices in under 1 minute**.

[Python](https://img.shields.io/badge/Python-3.x-blue)
[Pandas](https://img.shields.io/badge/Pandas-Data%20Processing-green)
[Tkinter](https://img.shields.io/badge/Tkinter-Desktop%20GUI-orange)
[Matplotlib](https://img.shields.io/badge/Matplotlib-Dashboard-red)

---

## Screenshots

### 1. Upload & Column Mapping
[Upload and Mapping](screenshots/01_upload_mapping.png)

### 2. Reconciliation Dashboard
[Dashboard](screenshots/02_dashboard.png)

### 3. Reconciled Excel Output
[Excel Output](screenshots/03_excel_output.png)

---

## Problem Statement

Reconciling the Tally purchase register with GSTR-2B manually in Excel takes 2-3 days every month, is error-prone, and makes it difficult to identify:

- Invoices present in books but missing in GSTR-2B (ITC not yet available)
- Invoices present in GSTR-2B but not recorded in books
- Duplicate entries and amount mismatches due to round-off differences

## Solution

This tool automates the complete workflow: **Upload → Map Columns → Reconcile → Dashboard → Download Excel**.

---

## Key Features

- **One-Click Reconciliation** — Upload Tally Purchase Register and GSTR-2B (`.xlsx` / `.csv`) and reconcile instantly
- **Configurable Column Mapping** — Map GSTIN, Invoice Number, Total Amount, Taxable Amount, IGST, CGST, and SGST from any file format, with checkbox selection to include or ignore individual fields
- **Smart Matching Logic** — GSTIN + Invoice Number as the combined matching key, with normalization of invoice formats (`INV/001`, `INV-001`, `INV 1` are treated as the same) and extraction of valid 15-character GSTINs
- **₹1 Round-Off Tolerance** — Amount differences up to ₹1 are treated as matched, eliminating false mismatches
- **Automated Remarks** — Every record is classified automatically (see table below)
- **Interactive Dashboard** — KPI cards with doughnut, pie, and bar charts showing reconciliation status, **Matched ITC**, and **ITC at Risk**
- **One-Click Excel Export** — Reconciled Tally sheet, GSTR-2B sheet, and a Summary sheet in a single workbook
- **Professional Themes** — 6 built-in themes including Charcoal Black, Midnight Blue, and Emerald Dark
- **Standalone Executable** — Packaged as a `.exe` using PyInstaller; no Python installation required for end users

## Reconciliation Remarks

| Remark | Meaning |
|---|---|
| **Matched** | GSTIN + Invoice found in both files and amounts match within ₹1 |
| **Not in 2B** | Present in Tally, missing in GSTR-2B |
| **Not in Tally** | Present in GSTR-2B, missing in Tally books |
| **Duplicate Entry** | Same GSTIN + Invoice appears more than once |
| **Unmatched - Amount Mismatch** | Invoice found in both, but amount differs by more than ₹1 |

## ITC Calculations

- **Matched ITC** = CGST + SGST + IGST of matched GSTR-2B records
- **ITC at Risk** = CGST + SGST + IGST of unmatched GSTR-2B records (requires vendor follow-up or book correction)

> ITC is calculated from the GSTR-2B side only to avoid double counting.

---

## Tech Stack

| Library | Purpose |
|---|---|
| **Python** | Core application logic |
| **Pandas** | Data processing, cleaning, and reconciliation |
| **Tkinter** | Desktop GUI (upload, mapping, dashboard) |
| **Matplotlib** | Doughnut, pie, and bar charts |
| **OpenPyXL** | Excel file reading and export |
| **Regex (`re`)** | GSTIN extraction and invoice number normalization |
| **PyInstaller** | Packaging as a standalone `.exe` |

## How the Matching Works

1. **Data Cleaning** — GSTINs are extracted and standardized; invoice numbers are normalized by removing special characters and leading zeros
2. **Key Generation** — A unique key is created by combining `GSTIN + Invoice Number`
3. **Duplicate Detection** — Repeated keys within a file are flagged as duplicates
4. **Dictionary Lookup** — Each Tally key is looked up directly in a GSTR-2B hash map instead of row-by-row comparison, keeping performance fast on large datasets
5. **Amount Validation** — Matched keys are validated against selected amount fields with ₹1 tolerance
6. **Classification & Reporting** — Remarks, KPI cards, charts, and the Excel summary are generated

---

## How to Use

1. Click **Upload Tally Purchase Register** and select your Excel/CSV file
2. Click **Upload GSTR-2B** and select the GSTR-2B file downloaded from the GST portal
3. Verify the **column mapping**; uncheck any field you do not want to include in matching
4. Click **RECONCILE**
5. View KPI cards and charts on the **Dashboard** tab
6. Click **Download Reconciled Excel** to save the output with remarks and summary

> **Note:** The first row of both files should contain column headers.

## Impact

- Reconciled **5,000+ invoices in under 1 minute**, compared to **2-3 days** of manual effort
- Significantly reduced manual work and mismatch errors
- Improved ITC claim accuracy by clearly highlighting ITC at Risk for vendor follow-up

## Future Enhancements

- GSTR-2A support and multi-month reconciliation
- Vendor-wise ITC summary and follow-up list generation
- Invoice date and place-of-supply based matching rules

---

## Author

**Name: Kaushal Verma** — Finance Data Analyst
- LinkedIn: [Your LinkedIn Profile](https://www.linkedin.com/in/YOUR_PROFILE)
- GitHub: [@YOUR_USERNAME](https://github.com/YOUR_USERNAME)

*Built from hands-on GST compliance experience (GSTR-1, GSTR-3B, GSTR-2A/2B reconciliation) combined with Python automation.*
