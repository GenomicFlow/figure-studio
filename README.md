![GenomicFlow · Figure Studio](./cover.jpg)

# Figure Studio

Turn a CSV table into a figure in Google Colab or Jupyter. Each notebook works on its own and opens with a small, fictional dataset. Pick a preview to open the corresponding notebook in Colab.

| 01 · Percentage heatmap | 02 · Binary matrix |
| :---: | :---: |
| [![Percentage heatmap by site and month](./PercentageMap.png)](https://colab.research.google.com/github/GenomicFlow/figure-studio/blob/main/PercentageMap.ipynb) | [![Binary checklist by session](./BinaryGrid.png)](https://colab.research.google.com/github/GenomicFlow/figure-studio/blob/main/BinaryGrid.ipynb) |
| [**Open in Colab ↗**](https://colab.research.google.com/github/GenomicFlow/figure-studio/blob/main/PercentageMap.ipynb) · [Source](./PercentageMap.ipynb) | [**Open in Colab ↗**](https://colab.research.google.com/github/GenomicFlow/figure-studio/blob/main/BinaryGrid.ipynb) · [Source](./BinaryGrid.ipynb) |
| **03 · Counts and shares** | **04 · Grouped scatter plot** |
| [![Ranked bars with counts and shares of total visits](./CategoryCounts.png)](https://colab.research.google.com/github/GenomicFlow/figure-studio/blob/main/CategoryCounts.ipynb) | [![Time versus distance by route, encoded with shape and color](./GroupedScatter.png)](https://colab.research.google.com/github/GenomicFlow/figure-studio/blob/main/GroupedScatter.ipynb) |
| [**Open in Colab ↗**](https://colab.research.google.com/github/GenomicFlow/figure-studio/blob/main/CategoryCounts.ipynb) · [Source](./CategoryCounts.ipynb) | [**Open in Colab ↗**](https://colab.research.google.com/github/GenomicFlow/figure-studio/blob/main/GroupedScatter.ipynb) · [Source](./GroupedScatter.ipynb) |

## Make a figure

1. Open a notebook and run all three code cells to see the example.
2. In **Figure settings**, change the title and select **Light** or **Dark**. To use your own table, set `SOURCE` to **Colab upload** or **Local file**. For a local file, set `LOCAL_FILE` to its path.
3. Enable `EXPORT_ZIP` and run the cells again. In Colab, enable `DOWNLOAD` as well for a browser download.

The ZIP contains a **300 dpi PNG**, a **PDF** and an **SVG**. Repeating the export replaces the ZIP in the working directory. Check titles, labels and plotted values before sharing. Only upload data you have permission to use in the selected runtime.

## Choose a CSV layout

Use UTF-8, a header row with unique names, commas between fields and a decimal point. Each notebook includes example rows.

**Try a downloadable example:** [percentage-map-example.csv](./percentage-map-example.csv) ([raw CSV](https://raw.githubusercontent.com/GenomicFlow/figure-studio/main/percentage-map-example.csv)). Save the raw file and select **Colab upload** in the Percentage heatmap notebook. The fictional table includes a decimal, a zero and a missing value. If Excel exports semicolon-separated fields or decimal commas, export a comma-delimited CSV with decimal points before uploading.

| Figure | Columns in order | How to read it |
| --- | --- | --- |
| Percentage heatmap | Row label, then percentages from 0 to 100 | The scale stays fixed. Hatching marks empty cells. |
| Binary matrix | Row label, then flags of 0 or 1 | Empty cells stay distinct from zeros. The grid preserves row order. |
| Counts and shares | Category, then a nonnegative integer count | Each share uses the sum of all counts. Sorting is optional. |
| Grouped scatter plot | Numeric x, numeric y, group | Each row becomes a point. Both shape and color identify the group. |

## Local use and checks

In a Python 3.10+ Jupyter environment, run `python -m pip install -r requirements.txt` and open any notebook. The examples need no external data.

All four examples rendered in IPython. Both themes, local CSV input, invalid tables and PNG, PDF and SVG exports were checked with Python 3.12, NumPy 2.3.5 and Matplotlib 3.10.8. The Colab upload and download dialogs require a live Colab session.

[GenomicFlow](https://github.com/GenomicFlow) maintains Figure Studio. ChatGPT generated the code, fictional examples and cover illustration. The figure previews were rendered with [Matplotlib](https://matplotlib.org/) and [NumPy](https://numpy.org/).
