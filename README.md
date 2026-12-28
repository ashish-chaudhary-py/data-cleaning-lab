# Data Cleaning Portfolio

A collection of end-to-end data cleaning and preprocessing notebooks using Python and pandas on messy, real-world datasets.

## Projects

| # | Dataset | Key Cleaning Tasks | Notebook |
| :--- | :--- | :--- | :--- |
| 01 | **FIFA 21 Player Data** | Parsing currency/weight/height strings, fixing mixed types (`Hits` with `"K"` suffixes), handling missing values, stripping newline characters | [View Notebook](./fifa21/notebooks/01_fifa21_data_cleaning.ipynb) |

*(More datasets coming soon...)*

## Repository Structure

```text
Data-Cleaning/
├── fifa21/
│   ├── data/
│   │   └── raw/               # Raw datasets (ignored by Git)
│   └── notebooks/
│       └── 01_fifa21_data_cleaning.ipynb
├── pyproject.toml
├── uv.lock
└── README.md
```

## Setup & Installation

This project uses **[uv](https://astral.sh)** for fast Python package management.

1. **Clone the repository:**
   ```bash
   git clone https://github.com<your-username>/<your-repo-name>.git
   cd Data-Cleaning
   ```

2. **Install dependencies and create the virtual environment:**
   ```bash
   uv sync
   ```

3. **Download the raw dataset:**
   Raw CSV files are excluded from this repository. Download the dataset (e.g., from Kaggle) and place it inside the corresponding `data/raw/` folder before running a notebook.