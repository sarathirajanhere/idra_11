# Company Employee Data Cleaning — Day 11 👥

A data cleaning case study demonstrating how to transform a **messy employee dataset** into a clean, analysis-ready format using **Pandas**. Showcases real-world data quality issues and their resolutions.

## Datasets

| File | Description |
|------|-------------|
| `Day11_Messy_Company_Employee_Dataset.csv` | Raw data with quality issues (157 rows, 12 cols) |
| `Day11_Cleaned_Company_Employee_Dataset.csv` | Cleaned output |

## Notebook: `Day11_Cleaned_Company_Employee_Dataset.ipynb`

Demonstrates fixing:

- **Missing Values** — Identification and reporting (6 columns with 1.27%-3.18% missing)
- **Duplicate Records** — Detection (7 duplicate rows, 4 duplicate Employee_IDs)
- **Data Type Correction** — Age, Salary, Experience to numeric; Joining_Date to datetime
- **Categorical Standardization** — Gender, Department, Work_Mode value mapping
- **Missing Value Imputation** — Median for numeric, mode for categorical
- **Duplicate Removal** — Keep first occurrence
- **Before/After Validation** — Comparison of data quality metrics
- **Export Cleaned Dataset** — Ready for analysis

## Dataset Columns

Employee_ID, Employee_Name, Department, Job_Title, Age, Gender, Annual_Salary, Experience_Years, Joining_Date, City, Performance_Score, Work_Mode

## Tech Stack

- **Language**: Python 3.x
- **Environment**: Jupyter Notebook / Google Colab
- **Libraries**: `pandas`, `numpy`

## Installation

```bash
git clone https://github.com/sarathirajanhere/idra_11.git
cd idra_11
```

## Usage

### Google Colab (Recommended)
1. Open [colab.research.google.com](https://colab.research.google.com)
2. Upload all 3 files:
   - `Day11_Cleaned_Company_Employee_Dataset.ipynb`
   - `Day11_Messy_Company_Employee_Dataset.csv`
   - `Day11_Cleaned_Company_Employee_Dataset.csv` (for comparison)
3. Run all cells

### Local Jupyter
```bash
pip install pandas numpy jupyter
jupyter notebook Day11_Cleaned_Company_Employee_Dataset.ipynb
```

## File Structure

```
idra_11/
├── Day11_Cleaned_Company_Employee_Dataset.ipynb      # Cleaning notebook
├── Day11_Cleaned_Company_Employee_Dataset.csv        # Clean output
├── Day11_Messy_Company_Employee_Dataset.csv          # Raw input
└── README.md                                          # This file
```

## Cleaning Pipeline

```
Raw CSV → Inspect → Identify Issues → Type Correction → 
Standardize Categories → Impute Missing → Remove Duplicates → 
Validate → Export Clean CSV
```

## Key Techniques

- `isnull().sum()` — Missing value audit
- `duplicated()` / `drop_duplicates()` — Duplicate handling
- `pd.to_numeric()` / `pd.to_datetime()` — Type coercion
- `map()` / `replace()` — Categorical standardization
- `fillna()` with `median()`/`mode()` — Smart imputation
- `describe()` before/after — Validation

## Learning Outcomes

- Systematic data quality assessment
- Reproducible cleaning pipelines
- Handling dirty real-world data
- Documentation of transformations

---

*Part of the IDRA learning series — progressive data science curriculum (Day 11 of 11, final day).*