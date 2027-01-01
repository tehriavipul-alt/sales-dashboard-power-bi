# Measures in this report

| Measure | What it means | DAX |
| --- | --- | --- |
| Total Sales | Money from sales, before any costs | `SUM(Sales[SalesAmount])` |
| Total Cost | What the products cost to make or buy | `SUM(Sales[Cost])` |
| Profit | Sales less product cost | `[Total Sales] - [Total Cost]` |
| Profit Margin | Profit kept from each dollar of sales | `DIVIDE([Profit], [Total Sales])` |
| Orders | Number of different orders | `DISTINCTCOUNT(Sales[OrderNumber])` |
| Average Order Value | Average money per order | `DIVIDE([Total Sales], [Orders])` |
| Customers | Number of different customers who bought | `DISTINCTCOUNT(Sales[CustomerKey])` |
| Sales Last Year | Sales in the same period one year earlier | `CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date]))` |
| Sales Growth | Change from last year. Blank unless one year is selected | `IF( HASONEVALUE('Date'[Year]), DIVIDE([Total Sales] - [Sales Last Year], [Sales Last Year]) )` |
| Repeat Customers | Customers with more than one order in the chosen period | `COUNTROWS(FILTER(VALUES(Sales[CustomerKey]), [Orders] > 1))` |
| Repeat Customer Rate | Share of customers who ordered more than once | `DIVIDE([Repeat Customers], [Customers])` |
| Repeat Share of Sales | Share of sales that came from repeat customers | `DIVIDE( SUMX(FILTER(VALUES(Sales[CustomerKey]), [Orders] > 1), [Total Sales]), [Total Sales] )` |
| Bike Orders | Orders with at least one bike | `CALCULATE([Orders], 'Product'[Category] = "Bikes")` |
| Bike Orders With Accessory | Bike orders that also had an accessory | `VAR BikeOrders = CALCULATETABLE(VALUES(Sales[OrderNumber]), 'Product'[Category] = "Bikes") VAR AccessoryOrders = CALCULATETABLE(VALUES(Sales[OrderNumber]), 'Product'[Category] = "Accessories") RETURN COUNTROWS(INTERSECT(BikeOrders, AccessoryOrders))` |
| Accessory Attach Rate | Share of bike orders that also had an accessory | `DIVIDE([Bike Orders With Accessory], [Bike Orders])` |
| Share of Total Sales | A product group as a share of all products | `DIVIDE([Total Sales], CALCULATE([Total Sales], ALL('Product')))` |
