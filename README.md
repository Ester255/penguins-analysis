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

This project was created using Python 3.14.7.

1. Download or clone this repository.
2. Open a terminal in the main project folder.
3. Install the required packages using `pip install -r requirements.txt`.
4. Open `notebooks/analysis.ipynb` in JupyterLab.
5. Restart the kernel and run all the cells.

## Key Findings

* The original dataset contained 344 rows and 333 remained after cleaning.
* No duplicate rows were found.
* The sex column had 11 missing values and each body measurement column had 2 missing values.
* Gentoo penguins had the highest average body mass.
* Gentoo penguins also had the longest flippers on average.

## Limitations and Future Work

* Removing 11 rows with missing values could affect the results.
* The dataset only includes certain penguin species and islands, so it does not represent all penguins.
* In the future I would compare body measurements between male and female penguins within each species and explore how missing values could affect my findings.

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