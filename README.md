# Data Validation & ETL Toolkit

A modular **Python (`pandas`, `openpyxl`)** validation and ingestion utility designed to audit operational and screening records before downstream reporting or database loading.

## Key Capabilities
- **Schema & Required-Field Checks:** Verifies required columns and flags missing (`NaN`/blank) values.
- **14-Digit National ID Validation:** Checks length, numeric format, and basic structural consistency (century digit and embedded birth-date alignment when present).
- **Date & Temporal Logic Checks:** Parses dates safely and flags invalid dates or out-of-range values.
- **Phone Number Normalization & Validation:** Strips formatting characters and validates standard mobile/phone digit patterns.
- **Duplicate Detection:** Identifies exact and key-based duplicate records (`national_id` / record keys).
- **Actionable Audit Outputs:** Exports clean valid records (`valid_records.xlsx`), rejected rows with explicit error reasons (`rejected_records.xlsx`), and a summary audit log (`validation_summary.json`).

## Quick Start
```bash
pip install -r requirements.txt
python validate_records.py --input sample_data/sample_records.csv --output-dir output/
