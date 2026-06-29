# Titanic Data Profiling & Exploratory Analysis

An Automated Exploratory Data Analysis (EDA) of the classic Titanic dataset. This project leverages `ydata-profiling` to quickly generate comprehensive data summaries, detect missing values, analyze distributions, and highlight correlations among passenger attributes.

## Features Covered
- **Data Quality Assessment:** Tracking missing values in fields like `Age`, `Cabin`, and `Embarked`.
- **Distribution Analysis:** Examining passenger age demographics, fare distributions, and class splits.
- **Correlation Maps:** Visualizing relationships between variables (e.g., how `Pclass` and `Sex` correlate with `Survived`).
- **Interactive Report:** Generating a standalone HTML report containing deep-dive visualizations.

## Repository Structure
├── PandasProfiling.ipynb   # Jupyter Notebook containing data loading and profiling code
├── output.html             # The standalone interactive profiling report
├── train.csv               # Titanic training dataset
└── README.md               # Project documentation

## Install required packages:
This project requires modern Python libraries compatible with Python 3.13+.
Note that the older pandas-profiling library has been replaced by ydata-profiling
pip install pandas ydata-profiling

## How to Run
Launch your Jupyter environment:
Bash
jupyter lab
Open PandasProfiling.ipynb and run the cells.
The script will ingest train.csv and output an interactive report named output.html.

## Insights Preview

The generated report uncovers clear historical trends:

*Strong survival correlation among female passengers ("Women and children first").
*Higher mortality rates observed among 3rd class (Pclass = 3) ticket holders.
*Significant data sparsity within the Cabin feature.
