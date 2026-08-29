# Sales Superstore Dashboard — A Data Story in Power BI

> *"We have the numbers. We just can't see them."*
> That one sentence from a retail manager is where this project began.

![Dashboard Preview](screenshots/main_dashboard.png)

---

## Chapter 1 — The Problem

Picture a superstore chain spread across the United States. Thousands of orders every month, four regions, three customer segments, seventeen product sub-categories — and all of it living inside a spreadsheet nobody enjoys opening.

The management team keeps asking simple questions that take hours to answer:

- Which categories actually make us money — not just revenue, but *profit*?
- Are we growing year over year, or just getting busier?
- Which states deserve more inventory next quarter?
- How are people paying, and how fast are we delivering?
- What will next month look like?

Spreadsheets can answer those questions. They just can't answer them *in seconds*.

## Chapter 2 — The Data

The story is told using the **Superstore Sales Dataset** — order-level retail transactions from a U.S.-based superstore.

- **~5,900** order line items
- **2019 – 2020**
- Format: Excel (`.xlsx`)

| Column | What it tells us |
|---|---|
| Order ID | Unique identifier for each order |
| Order Date / Ship Date | When it was bought, when it left the warehouse |
| Ship Mode | Standard, Second Class, First Class, Same Day |
| Customer ID / Name | Who bought it |
| Segment | Consumer, Corporate, Home Office |
| Country / City / State / Region | Where it went |
| Product ID / Category / Sub-Category / Name | What was sold |
| Sales / Quantity / Profit | The money story |
| Returns | Did it come back? |
| Payment Mode | Cards, COD, Online |

## Chapter 3 — Building It

| Step | What happened |
|---|---|
| **1. Clean** | Loaded the raw file into Power Query, fixed missing `Returns` values, standardized date fields. |
| **2. Model** | Structured the model around Orders, Products and Geography so every visual can be sliced by region, category and time. |
| **3. Measure** | Wrote DAX for Sales, Quantity, Profit and Average Delivery Days (Ship Date − Order Date). |
| **4. Design** | A single-page, dark-themed executive dashboard: KPI cards, YoY trend lines, donut splits, and a U.S. map. |
| **5. Forecast** | A dedicated page projecting sales **15 days** ahead from historical order trends. |

**Tools:** Power BI Desktop · Power Query · DAX · Time Series Forecasting · Excel

## Chapter 4 — What the Data Said

- **1.6M** in total sales, **22K** units sold, **175K** in profit.
- Orders reach the customer in **4 days** on average.
- The **Consumer** segment drives nearly half of all sales (48%), then Corporate (33%) and Home Office (19%).
- **Cash on Delivery wins** — 43% of payments, ahead of Online (35%) and Cards (22%).
- **Office Supplies** leads by category; **Phones** and **Chairs** lead by sub-category.
- **Standard Class** carries roughly half of every shipment.
- Both Sales and Profit **improved from 2019 to 2020**, with a clear seasonal climb toward year end.
- **California, New York and Washington** are the strongest states by sales volume.

## Chapter 5 — The Forecast

![Forecast Dashboard](screenshots/forecast_dashboard.png)

The forecast page projects the next **15 days** of sales, giving the planning team a short runway for inventory and staffing decisions instead of a guess.

---

## Try It Yourself

1. Clone or download this repository.
2. Keep `data/SuperStore_Sales_DataSet.xlsx` where it is (or re-point the source if you move it).
3. Open `power_bi_project.pbix` in **Power BI Desktop**.
4. Refresh if prompted, then explore with the region buttons, category filters and the forecast slider.

## Repository Structure

```
sales-superstore-dashboard/
│
├── power_bi_project.pbix        # Power BI dashboard file
├── data/
│   └── SuperStore_Sales_DataSet.xlsx
├── screenshots/
│   ├── main_dashboard.png
│   └── forecast_dashboard.png
└── README.md
```

## About Me

Built by **Mudasir Ahmed**, IT student at the University of Sindh, as part of a growing data analytics portfolio focused on business intelligence and dashboard design.

- GitHub: [github.com/Mudasirahmed31](https://github.com/Mudasirahmed31)
