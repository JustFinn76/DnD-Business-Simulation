# DnD Business Simulation
 
A Monte Carlo simulation of owning a business in D&D 5e. It rolls every d100 for you, using the [Thieves Guild business tables](https://www.thievesguild.cc/core/businesses), so you can see how a business is likely to do over months and years without doing the math or rolling dice by hand.
 
## What it does
 
Each simulated month, the business rolls once on the Alternative Business Profits table (d100 plus a modifier) and gets one of 30+ outcomes: fires, bandits, taxes, a festival, a visit from a noble, the blessing of the gods, and so on. Each outcome changes the month's profit and sometimes the business's value.
 
The notebook runs thousands of independent 10-year histories of the same business and reports:
 
- the profit curve over time for the first three runs
- a histogram of total profit after 10 years across all runs
- the worst case, best case, average, and median profit
 
## Quick start
 
1. Open `DnD_Business_Simulation.ipynb` in [Google Colab](https://colab.research.google.com/) or Jupyter.
2. Change the settings at the top (see below) to match your business.
3. Run the cell.
 
Requires Python 3.10 or newer (it uses `match` statements), plus `numpy` and `matplotlib`.
 
## Settings
 
| Variable | Default | Meaning |
|---|---|---|
| `maintain` | `18 * 30` (540 gp) | Maintenance cost per period, usually staff wages. Table results multiply this. |
| `bValue` | `5000` | Starting value of the business in gp. Percent-of-value results use this. |
| `flatCost` | `100` | Fixed cost subtracted from profit every month. |
| `modifier` | `15` | Bonus added to every d100 roll. |
| `n` | `5000` | Number of simulated histories. |
| `years` | `10` | Years per history (12 events per year). |
 
## Sample results
 
With the default settings (5,000 runs of 10 years, 5,000 gp business, +15 modifier):
 
| Statistic | Total profit after 10 years |
|---|---|
| Worst run | -21,478 gp |
| Median | 13,479 gp |
| Average | 16,673 gp |
| Best run | 167,956 gp |
 
The average is higher than the median because a few lucky runs pull it up. Those runs hit the top outcomes (99 and 00), which raise the business's value, and a higher value makes every later percent-of-value result bigger.
 
## About the modifier
 
The modifier matters a lot in this table. With the default +15:
 
- The lowest possible roll is 16, so the worst outcomes (01 to 15: fire, seizure, market crash, bandits, vermin) can never happen.
- Any d100 of 85 or higher becomes a 100 (anything over 100 counts as "00"), so the top result, the blessing of the gods, comes up 16% of the time.
 
Try `modifier = 0` to see how a business with no bonuses does.
 
## How the table is implemented
 
- Every row of the table is its own `case` in `roll_business_event`.
- Each outcome applies both of the table's results together: the flat result (for example "maintenance cost x 1.5" or "1d6 x 5gp") and the by-value result (for example "1% of value + 2d10 x 5gp").
- The `+5%` and `+10%` value changes for rolls 99 and 00 are applied to the business's value, and losses of value (rolls 03 to 05) reduce it.
 
## Limitations
 
- The business keeps rolling even after it's "lost" (rolls 01 and 02 set its value to 0). The optional fine to get it back isn't modeled.
- The modifier is the same every month. Marketing, repairs, and festivals from the "Modifiers to d100" table aren't modeled yet.
- Results are only as realistic as the table itself, which warns that large businesses can swing wildly.
 
## Credits
 
The table and rules come from the [Thieves Guild](https://www.thievesguild.cc/core/businesses), which builds on the "Running a Business" downtime activity in the D&D 5e Dungeon Master's Guide (p. 129). This project isn't affiliated with either.
 
