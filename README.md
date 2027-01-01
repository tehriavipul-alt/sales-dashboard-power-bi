# Sales dashboard in Power BI

**Where do sales and profit come from, and what should the sales team do next?**

A three-page Power BI report on 58,414 sales lines from Adventure Works, Microsoft's sample bike company (2011 to 2013).

## What I found
- **Sales grew 180% in 2013**, from $5.8M to $16.4M. Profit margin stayed almost the same, at 41.4%.
- **Growth came from more orders, not bigger ones.** Orders rose from 3,269 to 21,289, while the average order fell from $1,787 to $768.
- **Bikes were 94% of 2013 sales, but they don't all earn the same.** Mountain bikes keep 45% of each sale as profit. Road bikes keep 38%.
- **Customers who come back matter most.** Over the three years, 37% of customers ordered more than once, and they brought in 77% of sales.
- **One bike order in four had no accessory in 2013:** 2,515 of 9,706.

## What I recommend
1. **Focus on second purchases.** Contact new customers after their first order.
2. **Show mountain bikes first** where a customer could choose either type.
3. **Offer an accessory with every bike.** It helps, but it's small: if every order without one added a typical accessory, that would be about $59,000 more profit in 2013.

## The report
| Page | Question it answers |
| --- | --- |
| Overview | How are we doing compared with last year? |
| Products | What sells, and what earns? |
| Customers | Who comes back? |

## How it is built
- **Star schema:** one Sales table linked to Date, Product, Customer and Territory.
- **16 DAX measures**, explained in [docs/measures.md](docs/measures.md).
- **Power Query** loads the four CSV files in `data/` and creates the Date table.

## Open it
1. Download this repository as a ZIP and extract it.
2. Open `Sales Dashboard.pbip` in a recent version of Power BI Desktop (Windows).
3. Select **Refresh**. If it asks how to connect, choose **Anonymous**.

The report reads its data from this repository, so you need an internet connection.

## Limits
- Adventure Works is a fictional company, so these findings show method, not a real market.
- Profit means sales less product cost. It leaves out shipping, staff and marketing.
- "Repeat" means more than one order in the period you choose, so one year shows fewer repeat customers than three.

## Data
Adapted from Microsoft's [AdventureWorks sample database](https://github.com/microsoft/sql-server-samples/tree/master/samples/databases/adventure-works), shared under the MIT licence. Partial years (2010 and 2014) and personal details are left out.
