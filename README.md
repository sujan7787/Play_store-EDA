# Google Play Store Analysis

Data cleaning in Python and an interactive Power BI report on 10,841 Google Play apps.

![Power BI report page](images/dashboard-1.png)

More pages: [page image 2](images/dashboard-2.png) · [page image 3](images/dashboard-3.png)

## What was done

1. Removed one corrupted row and converted reviews, size, installs and price to numbers
2. Split the last-updated date into day, month and year
3. Dropped duplicate apps, leaving 9,659 unique apps
4. Explored categories, ratings, prices and installs, then built the Power BI report

**Finding:** Family is the largest category (about 19% of apps), followed by Game. Beauty is the smallest, under 1%.

## Files

| File | What it is |
|---|---|
| `playstore.csv` | Raw data |
| `playstore.py` | Cleaning and analysis, exported from Google Colab |
| `playstore_cleaned.csv` | Cleaned data used in Power BI |
| `playstore metrics.pbix` | Report, opens in Power BI Desktop |

`playstore.py` uses `display()`, so run it in Jupyter or Colab.

## Author

Sujan Aryal · [GitHub](https://github.com/sujan7787)
