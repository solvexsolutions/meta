# ChatCode.md
Project/chat: Weekly Spend Analyzer
Date started: 2026-04-18
Goal: Take a CSV of transactions and return spend by category + flag weird outliers

## Specs
- **Language**: Python 3.11
- **Inputs**: transactions.csv with columns: date, description, amount, category
- **Output**: summary.csv + printed list of transactions >2 std dev from category mean
- **Constraints**: Use only pandas, no external APIs, run in <2 sec

## Versions
- **v1**: Basic groupby sum → Missed outliers, no date parsing
- **v2**: Added date parsing, z-score outlier detection → Works but slow on 10k+ rows
- **Final**: Vectorized z-score, added --month flag for filtering

## How to Run
1. pip install pandas
2. python spend_analyzer.py --file transactions.csv --month 2026-04
3. Check summary.csv and console for outliers

## Test Cases
- **Input**: 3 coffee purchases $5, $6, $50 → **Expected**: Flag $50 as outlier
- **Edge case**: Empty CSV → **Should**: Print "No data" and exit 0

## Notes
- TODO: Add matplotlib bar chart of top 5 categories
- Assumes amount is positive for spend, negative for income

Last updated: 2026-04-18