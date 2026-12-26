# Retail Orders Data Cleaning & Structural Validation

## Project Overview
Cleaned and validated a raw retail orders dataset containing **1,250 records** across 13 columns to prepare reliable data for downstream business analysis.

## Key Data Cleaning Steps
- **Deduplication:** Identified and removed **37 exact duplicate rows**.
- **Text & Whitespace Standardization:** Trimmed leading/trailing spaces and converted `customer_name`, `city`, `category`, `payment_method`, and `delivery_status` to consistent casing.
- **Geographic & Category Normalization:** Standardized city variants (`Baroda` → `Vadodara`, `Bangalore` → `Bengaluru`, `Gurgaon` → `Gurugram`, `Madras` → `Chennai`, `Mysore` → `Mysuru`, `Trivandrum` → `Thiruvananthapuram`) and category labels (`Home and Kitchen` → `Home & Kitchen`, `Sport` → `Sports`).
- **Numeric & Outlier Cleaning:** Stripped currency symbols (`Rs.`, `₹`) from `unit_price`, removed **24 invalid rows** with `quantity <= 0`, standardized `discount` values to a `0–1` decimal scale, and cleared **14 out-of-range ratings** outside `1–5`.
- **Date Normalization:** Converted mixed date formats (`DD/MM/YYYY`, `Month DD, YYYY`, `YYYY-MM-DD`) into ISO format (`YYYY-MM-DD`).

## Results
- **Raw Records:** 1,250
- **Removed Records:** 61 (37 duplicates + 24 invalid quantities)
- **Final Validated Records:** 1,189 (Passed all 9 structural validation checks)

## Tools Used
- Google Sheets / Microsoft Excel (Data Cleanup, `ARRAYFORMULA`, `REGEXMATCH`, `PROPER`, `TRIM`, Data Validation)
