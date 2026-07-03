# Data Visualization Basics

A hands-on notebook comparing **Seaborn** and **Matplotlib** for common chart types, using the built-in `tips` dataset.

## What's inside

The notebook walks through six chart types, each shown two ways — once with Seaborn's high-level API, once with Matplotlib's lower-level API — so you can see how the same plot is built in both libraries.

| Chart type | Seaborn | Matplotlib |
|---|---|---|
| Histogram | `sns.histplot()` | `plt.hist()` |
| Bar chart | `sns.barplot()` | `plt.barh()` |
| Box plot | `sns.boxplot()` | `plt.boxplot()` |
| Scatter plot | `sns.scatterplot()` | `plt.scatter()` |
| Heatmap | `sns.heatmap()` | `plt.imshow()` |

Each section loads and inspects `tips_df` (via `sns.load_dataset('tips')`), then plots one or more of its columns: `total_bill`, `tip`, `size`, `day`, `sex`, and `time`.

## Dataset

The [`tips` dataset](https://github.com/mwaskom/seaborn-data) is loaded directly from Seaborn's sample data repository — no download needed, just an internet connection the first time it's fetched. It contains 244 restaurant bills with columns:

- `total_bill`, `tip` — numeric, dollar amounts
- `size` — numeric, party size
- `sex`, `smoker`, `day`, `time` — categorical

## Getting started

### Requirements
```
pandas
seaborn
matplotlib
jupyter
```

### Install
```bash
pip install pandas seaborn matplotlib jupyter
```

### Run
```bash
jupyter notebook data_viz_basics.ipynb
```
Run the cells top to bottom — the dataset load cell must run first, since every later cell depends on `tips_df`.

## Notes

- The box plot cells save their figures to disk as `Seaborn_boxplot.png` and `Matplotlib_boxplot.png` in the working directory.
- The heatmap aggregates `total_bill` by `day` and `time` using `pivot_table(aggfunc='sum')`, since a plain `pivot()` fails on this data (multiple bills share the same day/time combination).
- Matplotlib plots that don't call `plt.savefig()` are shown but not saved — add a `savefig()` call before `plt.show()` if you want to keep a copy.

## Project Source
Project inspired by [roadmap.sh](https://roadmap.sh/projects/data-visualization-tutorial)