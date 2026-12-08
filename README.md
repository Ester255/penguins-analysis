# Palmer Penguins Analysis

This project looks at the Palmer Penguins dataset. I want to compare penguin body measurements and see how they are different between species. I am using Python and pandas to clean and look through the data.

## Analysis Question

How do body mass and flipper length compare between the different penguin species?

## Data Sources

* Palmer Penguins dataset, accessed December 7, 2026.
* The original file is saved in `data/raw/penguins.csv`.
* License: CC0.

See `data/README.md` for more information about the data and its limits.

## How to Run This Project

1. Download or clone this repository.
2. Open `notebooks/analysis.ipynb` in JupyterLab.
3. Restart the kernel and run all the cells.

## Initial Findings

* The dataset has 344 rows.
* The sex column has 11 missing values.
* The measurement columns each have 2 missing values.

## Limitations and Future Work

* Some of the data is missing, so I need to clean it before the final analysis.
* The dataset only includes certain penguin species and islands.
* Next I will clean the data and compare the measurements between species.

## Project Structure

```text
penguins-analysis/
├── data/
│   ├── raw/
│   │   └── penguins.csv
│   └── README.md
├── notebooks/
│   └── analysis.ipynb
├── output/
│   └── figures/
├── .gitignore
└── README.md
```

## Author

Wendy Guzman, December 2026. Built for CIS215 Foundations of Data Analytics at Phoenix College.