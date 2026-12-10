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

* I removed 11 rows that had missing values before doing the analysis.
* The dataset only includes certain penguin species and islands, so it does not represent every penguin.
* I compared body mass and flipper length between the three species and found that Gentoo penguins were heavier and had longer flippers on average.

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

## AI Tool

AI tool used: ChatGPT, GPT-5.6 luna. I used it for guidance when I got confused with Git and file paths.