# Top 35 Paper Analysis (Template)

Template repository for running reproducible paper analysis workflows using Python, Excel input data, and structured output folders for figures, tables, and logs.

## Project Goal

This template is designed to help you:

- Keep all analysis code organized and repeatable
- Store raw/input data in one place
- Save outputs in a clean, predictable structure
- Separate configuration from analysis logic

## Project Structure

```text
top-35-paper-analysis/
├── analysis/                 # Analysis scripts/modules (one file per analysis step)
├── data/                     # Input datasets (e.g., .xlsx files)
├── results/
│   ├── figures/              # Generated charts and visual outputs
│   ├── tables/               # Generated summary/statistical tables
│   └── logs/                 # Run logs and execution metadata
├── utils/                    # Shared helper functions (I/O, plotting, cleaning, etc.)
├── config.py                 # Central paths and runtime configuration
├── run_all_analyses.py       # Main entry point to run the full workflow
├── requirements.txt          # Python dependencies
└── README.md
```

## Requirements

- Python 3.9+ (recommended)
- Dependencies listed in `requirements.txt`:
  - `pandas`
  - `matplotlib`
  - `openpyxl`

## Setup

1. Clone or open this repository.
2. Create and activate a virtual environment.
3. Install dependencies.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Configuration

Edit `config.py` before running analyses:

- `DATA_FILE`: path to the input Excel file (currently placeholder: `data/filename.xlsx`)
- `EXCEL_SHEET_NAME`: target worksheet name (currently placeholder: `sheetname`)
- `RESULTS_DIR`, `FIGURES_DIR`, `TABLES_DIR`, `LOGS_DIR`: output directories

Update at least:

- The Excel filename in `data/`
- The Excel sheet name you want to analyze

## Running the Analysis

Once configured, run:

```bash
python run_all_analyses.py
```

The script should orchestrate all analysis steps and write outputs to `results/`.

## How to Extend This Template

- Add analysis modules under `analysis/` (for example: `analysis/descriptive_stats.py`, `analysis/plots.py`)
- Put reusable helper functions in `utils/`
- Import and execute each analysis step from `run_all_analyses.py`
- Save charts to `results/figures/` and tables to `results/tables/`
- Write run/debug information to `results/logs/`

## Recommended Workflow

1. Place input Excel file in `data/`
2. Update `config.py`
3. Run `python run_all_analyses.py`
4. Review outputs in `results/`
5. Iterate on scripts in `analysis/` and `utils/`

## Notes

- Keep large raw datasets out of version control when possible.
- Use clear file names for outputs (for example: `figure_01_distribution.png`, `table_02_summary.csv`).
- Prefer deterministic analysis steps for reproducibility.
