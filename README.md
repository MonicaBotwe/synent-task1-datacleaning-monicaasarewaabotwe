# synent-task1-datacleaning-monicabotwe

**SYNET Tech Internship — Task 1: Data Cleaning & Preprocessing**
**Author:** Monica Asarewaa Botwe

---

## Problem Statement

Real-world datasets are rarely clean. The Titanic dataset contains missing values across multiple columns, inconsistent data types, and raw column naming conventions that make it unsuitable for direct analysis or machine learning. The goal of this task is to clean and preprocess the dataset so it is analysis-ready — with no missing values, correct data types, and standardized column names.

---

## Dataset Details

- **Dataset:** Titanic Dataset (`Titanic-Dataset.csv`)
- **Source:** Classic Titanic passenger records
- **Size:** 891 rows × 12 columns
- **Features:**

| Column | Description | Type |
|---|---|---|
| PassengerId | Unique passenger identifier | int |
| Survived | Survival status (0 = No, 1 = Yes) | int |
| Pclass | Passenger class (1st, 2nd, 3rd) | int |
| Name | Full name of passenger | object |
| Sex | Gender of passenger | object |
| Age | Age in years | float |
| SibSp | Number of siblings/spouses aboard | int |
| Parch | Number of parents/children aboard | int |
| Ticket | Ticket number | object |
| Fare | Passenger fare | float |
| Cabin | Cabin number | object |
| Embarked | Port of embarkation (C, Q, S) | object |

**Missing values before cleaning:**
- Age: 177 missing
- Cabin: 687 missing
- Embarked: 2 missing

---

## Approach

1. **Loaded the dataset** using `pandas`
2. **Explored the data** — checked shape, column names, data types, and summary statistics
3. **Handled missing values:**
   - `Age` — filled missing values with the column mean
   - `Cabin` — dropped the column entirely (687 out of 891 values were missing, ~77%)
   - `Embarked` — filled 2 missing values with `'S'` (most frequent port)
4. **Checked for duplicates** — no duplicate rows found
5. **Converted data types** — cast `Name`, `Sex`, `Ticket`, and `Embarked` columns to `string` type
6. **Renamed columns** to snake_case for consistency:
   - e.g., `PassengerId` → `passenger_id`, `Pclass` → `p_class`
7. **Exported** the cleaned dataset as `cleaned_titanic_dataset.csv`

---

## Results

| Metric | Before | After |
|---|---|---|
| Total columns | 12 | 11 (Cabin dropped) |
| Missing values | 866 | 0 |
| Duplicate rows | 0 | 0 |
| Column naming | Mixed case | snake_case |
| String columns typed | object | string |

The cleaned dataset (`cleaned_titanic_dataset.csv`) has:
- **891 rows × 11 columns**
- **Zero missing values**
- **Consistent data types**
- **Standardized column names** ready for downstream analysis or machine learning

---

## Files

```
synent-task1-datacleaning-monicabotwe/
├── Titanic_Dataset.ipynb          # Jupyter notebook with full cleaning steps
├── cleaned_titanic_dataset.csv    # Output: cleaned dataset
├── titanic dataset/               # Raw dataset folder
│   └── Titanic-Dataset.csv
└── README.md
```
