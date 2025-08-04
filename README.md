# Sales Data Cleaning

This project is about cleaning an Excel dataset called `sales_data_sample.xlsx`.

## What I Did

- I checked the file for any missing or empty values.
- I filled the blank values in some columns:
  - If `STATE` was blank, I wrote "Unknown"
  - If `TERRITORY` was blank, I wrote "Unknown"
  - If `POSTALCODE` was blank, I wrote "00000"
  - If `ADDRESSLINE2` was blank, I wrote "NA"
- I converted all postal codes to text format so that they are all the same.
- I cleaned the `PHONE` numbers by removing any spaces inside them.
- I also checked if there are any duplicate rows in the dataset. There were none.
- After doing all this, I saved the final cleaned file.

## Files Included

- `sales_data_cleaned_final.xlsx` → The final cleaned version of the dataset.
- `README.md` → This file where I explained what I did.

## How to Use

Just download the Excel file and open it. You can now use this data for analysis, reporting, or visualization without any issues.

