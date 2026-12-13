# Used Car Sales Analysis

Data cleaning and exploratory analysis of 10,000 used-car sales records with pandas, plus ten exploratory plots.

The business buys used cars, lists them, and waits. About one in five cars ever sells, and nearly half of the cars that do sell lose money. The project started as a cleaning exercise and ended up being about how misleading the averages are.

## What is in this repo

| File | What it is |
| --- | --- |
| `used_car_sales_cleaning.ipynb` | The full notebook: exploration, cleaning, analysis and the 10 plots |
| `plots/01_inventory_flow.png` | Cars bought vs sold per year, with cumulative stock still sitting on the lot |
| `plots/05_loss_rate_by_discount_band.png` | Share of sales at a loss, grouped by how far the sale price sat below the listing price |
| `plots/08_days_to_sell.png` | Distribution of days from purchase to sale, with the median marked |

The notebook generates all ten plots into `plots/` when you run it.

## The dataset

10,000 rows, one per car, with the purchase date and price, the listing price, the sale status, the sold date and price where a sale happened, the sales agent, and attributes of the car (manufacturer, type, colour, gearbox, energy, mileage, manufactured year).

The raw file is not included in this repo. The notebook reads it as `used_car_sales.csv` from the same folder, so drop the file next to the notebook before running it.

## Cleaning

The cleaning worked on a copy of the raw data and is written so each step prints what it found and what it changed:

- **Column names** normalised: lowercased, spaces and dashes replaced with underscores, `$` and `%` spelled out.
- **IDs** were numeric and had lost their leading zeros, so they were zero-filled back to six characters. All 10,000 are unique.
- **Dates** parsed from `MM/DD/YYYY` text into real datetime columns.
- **Duplicates** dropped.
- **Whitespace** stripped from every text column.
- **Unsold cars** carried a placeholder sold date of `1970-01-01` and a sold price of 0. Both were set to missing, so "sold price" means a sale that actually happened.
- **Margin** recalculated from sold price and purchase price and checked against the recorded margin column.
- **Days to sell** derived as sold date minus purchase date.
- **Three integrity flags** were added, and the rows they caught were removed from the analysis rather than kept as if they were business facts:
  - 213 rows had a sold date **earlier than the purchase date**.
  - rows where the purchase date came before the car's manufactured year.
  - rows sold above the listing price.

After cleaning the notebook writes `used_car_sales_clean.csv` next to itself (also not included here).

## Key findings

- **Only 21.66% of the 10,000 cars sold.** 2,166 cars sold and 7,834 were still in stock at the end of the period. Those unsold cars hold $52.6M of the $67.2M spent buying inventory, 78.3% of the capital.
- **44.6% of the completed sales lost money.** 967 of 2,166 sales went for less than the car was bought for, and after $178,091 of sales commission the whole lot nets about $99K on $14.6M of sold inventory.
- **The median car took 681 days to sell; the mean was 931.** That 250-day gap is a long tail of slow movers, not a typical car. Reporting the mean alone would overstate how long the normal car takes and hide how long the worst ones sit.
- **Discount is the strongest signal in the data.** The average discount per sales agent and that agent's loss rate correlate at 0.883 across 27 agents: the agents discounting hardest are the ones losing money. Grouped by how far the sale price fell below the listing price, the loss rate goes 0.0% up to 5% discount, 9.1% at 5-10%, 47.9% at 10-20%, and 91.8% above 20%.

## Running the notebook

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install pandas numpy matplotlib jupyter
jupyter lab used_car_sales_cleaning.ipynb
```

Put `used_car_sales.csv` in the repo folder first. The notebook runs top to bottom; section 4 writes the plots to `plots/`. Requires Python 3.9 or newer.
