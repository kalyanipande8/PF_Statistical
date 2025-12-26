# Automated Statistical Tool for Protein Footprinting MS Data

A Python CLI tool for automated statistical evaluation of protein footprinting mass spectrometry data.

## Features
- Automated processing of MS datasets
- Statistical evaluation using standard strategies (t-test, fold change)
- Benchmarking capabilities

## Requirements
- Python 3.8+
- pandas, numpy, scipy, matplotlib, click

## Installation

1. Create a virtual environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

### Running via CLI
```bash
python -m src.main --input data/sample.csv --output results.csv
```

### Running via VS Code Task
Open the Command Palette (Cmd+Shift+P) and select **Tasks: Run Task** -> **Run Analysis**.

## Input Format
The input file (CSV or Excel) should contain the following columns (example):
- `protein`
- `peptide`
- `control_mean`
- `treated_mean`

## Output
The output is a CSV file containing the statistical analysis results.
