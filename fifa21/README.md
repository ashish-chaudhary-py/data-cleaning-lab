# FIFA 21 Player Data Cleaning

End-to-end preprocessing of the raw FIFA 21 player dataset (`18,979` rows × `77` columns) to resolve mixed data types, standardize physical and financial units, and prepare the data for analysis.

## Dataset Source
* **Source:** [FIFA 21 Complete Player Dataset on Kaggle](https://kaggle.com)
* **Local Setup:** Download `fifa21_raw_data_v2.csv` and place it inside `fifa21/data/raw/` before running the notebook.

## Key Cleaning Steps
* **Mixed Types & Missing Values (`Hits`):** Parsed shorthand `"K"` strings (e.g., `"1.6K"` → `1600`), imputed `2,595` missing entries with `0` (avoiding mean distortion from superstar outliers), and downcast to `int16`.
* **Contract & Dates (`Contract`, `Joined`, `Loan Date End`):** Split `Contract` into `Contract_Type` (`Active`, `Loan`, `Free`), `Contract_Start`, and `Contract_End`. Converted `Joined` and `Loan Date End` to `datetime64`.
* **Text Formatting (`Club`, `W/F`, `SM`, `IR`, `↓OVA`):** Stripped leading `\n` newlines from `Club`, removed `★` characters from star ratings (casting to `int8`), and renamed `↓OVA` to `OVA`.
* **Unit Standardization (`Height`, `Weight`):** Converted mixed imperial/metric strings (`5'11"`, `170cm` and `159lbs`, `72kg`) into metric `Height_cm` and `Weight_kg` (`Int16`).
* **Currency Parsing (`Value`, `Wage`, `Release Clause`):** Stripped `€` symbols and scaled `K`/`M` suffixes into `Wage (in K)`, `Value (in M)`, and `Release Clause (in M)`.

## Output
* Cleaned dataset exported to `fifa21/data/processed/` in both `.parquet` (type-preserving) and `.csv` formats.