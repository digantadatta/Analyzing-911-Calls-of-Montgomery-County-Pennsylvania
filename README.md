# Analyzing 911 Calls of Montgomery County, Pennsylvania

A Jupyter notebook that explores 911 emergency call records for Montgomery County, Pennsylvania (the notebook title covers 2015 - 2020). It cleans the data, derives a few time and category columns, and visualises where and why calls are made.

## What the notebook does

`Analyzing 911 reported incidents 2015 - 2020.ipynb`:

- Loads `911.csv` and inspects it (`describe`, `info`, missing values).
- Cleaning: drops rows with a missing township (`twp`); leaves `zip` as is (it is only used for the top-10 zip chart).
- Feature engineering: converts `timeStamp` to a datetime and adds `year`, `month`, `day`, `dayofweek`, `dayofyear` and `hour`; splits `title` into a reason category (`EMS`, `Fire`, `Traffic`) and a specific reason (85 distinct values in the notebook output).
- Visualisation:
  - call categories (bar and pie charts, Plotly)
  - top 10 specific reasons (several chart styles)
  - top 10 zip codes (seaborn)
  - top townships (Plotly/cufflinks) and a Folium map with a marker at each township's mean latitude/longitude

The notebook is committed with its outputs, so it can be read on GitHub without running it.

## Tech stack

Python 3, Jupyter, pandas, NumPy, matplotlib, seaborn, Plotly, cufflinks, folium. The notebook metadata records Python 3.9.12.

## Data

The dataset is **not** included in this repository. The notebook expects a file named `911.csv` next to it, with these columns (as shown in the notebook output): `lat`, `lng`, `desc`, `zip`, `title`, `timeStamp`, `twp`, `addr`, `e`. The notebook output shows 663,522 rows before cleaning. Place your copy of the Montgomery County 911 data there; `911.csv` is git-ignored.

## Setup and run

```bash
git clone https://github.com/digantadatta/Analyzing-911-Calls-of-Montgomery-County-Pennsylvania.git
cd Analyzing-911-Calls-of-Montgomery-County-Pennsylvania
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
# put 911.csv in this folder, then:
jupyter notebook
```

Open the notebook and run all cells.

## Project structure

```
.
├── Analyzing 911 reported incidents 2015 - 2020.ipynb
├── requirements.txt
├── .github/workflows/ci.yml   # validates the notebook (nbformat + syntax check)
├── .gitignore
├── LICENSE
└── README.md
```

## Continuous integration

GitHub Actions validates the notebook JSON with `nbformat` and checks that every code cell parses. It does not execute the notebook, because the data file is not in the repository.

## Known limitations

- The data file is required but not provided.
- The notebook was written against older library versions. Several seaborn calls pass arguments positionally, which newer seaborn versions reject, so `requirements.txt` pins `seaborn<0.12` (and compatible matplotlib/plotly/pandas ranges). Only the notebook's import cell was checked against these ranges; the full notebook was not re-run because the data is not available.
- The last notebook cell (`data=df`) refers to a variable `df` that is never defined in the notebook, so "Run all" ends with a `NameError` (the saved output came from an interactive session).
- The call-category counts in the "Visualize" section are typed in by hand (`EMS 3265850`, `Traffic 227045`, `Fire 98797`) instead of computed from the data, and they sum to far more than the 663,522 rows shown in the notebook, so those charts should be treated with caution.
- Some chart titles/axis labels do not match their content (for example the top-reasons and township charts both use the title "Township" and the x-axis title "Day of Week").

## License

MIT, see [LICENSE](LICENSE).
