# Airport Flight Analysis

Exploratory analysis of airport flight counts, passenger volumes and recorded amounts.

## Requirements

Python 3, pandas, matplotlib and seaborn.

## Getting started

```bash
git clone https://github.com/MisaghMomeniB/airport-flight-analysis.git
cd airport-flight-analysis
pip install pandas matplotlib seaborn
python analysis.py
```

## Features and usage

Provide airport_flights.csv with Airport, Number of Flights, Number of Passengers and Amount columns. The script prints descriptive statistics, missing-value counts and totals, then shows airport bar charts and a correlation heatmap.

## Project structure

analysis.py — analysis pipeline; airport_flights.csv — expected input.

## Limitations and operational notes

Seaborn bar plots may aggregate repeated airport rows using means rather than totals. Confirm units, currency and dataset granularity before interpreting revenue or comparing airports.

## Contributing

Open an issue with reproduction steps or submit a focused pull request describing the change and how it was validated. Follow the repository's existing licensing terms.
