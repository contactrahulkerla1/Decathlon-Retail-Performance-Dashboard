# D# Decathlon Retail Performance Dashboard
 
A one-page interactive Power BI report that tracks sales, profitability, orders and product performance, comparing the current year to date (YTD) with the same period last year (PYTD).
 
> Portfolio project for learning purposes. Not affiliated with or endorsed by Decathlon.
 
![Dashboard preview](images/dashboard.png)
 
## Business problem
 
A retail management team wants a single view to answer:
 
- How do YTD net sales and gross profit compare with last year?
- Is gross margin improving, and by how many percentage points?
- How have units sold, order count and average order value changed?
- Which months grew or declined against the same period last year?
- Which sports, product types, regions and brands drive sales?
 
## Dashboard features
 
**Six KPI cards**, each with the YTD value, PYTD value and year-over-year change shown with ▲ / ▼:
 
| KPI | Definition |
|---|---|
| Net Sales | Sum of net sales |
| Gross Profit | Sum of gross profit |
| Gross Margin % | Gross profit / net sales (change in percentage points) |
| Units Sold | Quantity minus returned quantity |
| Total Orders | Distinct count of order IDs |
| Average Order Value | Net sales / distinct orders |
 
**Five visuals**
 
| Visual | What it shows |
|---|---|
| Monthly Net Sales (line) | Current year against previous year by month, up to the latest sales date |
| Net Sales YTD by Sport (bar) | Sports compared, with an average line |
| Product Type Performance (scatter) | Net sales against gross margin, bubble size by orders |
| Net Sales YTD by Region (donut) | Regional contribution |
| Net Sales YTD by Brand Label (bar) | Brands compared, with an average line |
 
**Filters:** State, Store Name, Sport, Product Tier and Payment Method dropdowns, plus a button that clears all slicers.
 
## Data model
 
A star schema with one fact table and three dimensions:
 
| Table | Type | Key fields |
|---|---|---|
| `sales` | Fact | Order_ID, Purchase_Date, Net_Sales_INR, Gross_Profit_INR, Quantity, Returned_Qty, Payment_Method |
| `products` | Dimension | Product_Key, Sport, Product_Type, Brand_Label, Product_Tier |
| `store` | Dimension | Store_Key, Store_Name, State, Region |
| `Date Table` | Calendar (DAX) | Date, Year, Month Name, Month Num |
 
Relationships:
 
- `sales[Product_ID]` → `products[Product_Key]`
- `sales[Store_ID]` → `store[Store_Key]`
- `sales[Purchase_Date]` → `Date Table[Date]`
 
## DAX highlights
 
Prior-year-to-date sales, cut off at the same day as the latest sales date:
 
```dax
Net Sales PYTD =
VAR PYend =
    EDATE ( CALCULATE ( MAX ( sales[Purchase_Date] ), REMOVEFILTERS () ), -12 )
RETURN
    CALCULATE (
        [Net Sales],
        REMOVEFILTERS (),
        sales[Purchase_Date] >= DATE ( YEAR ( PYend ), 1, 1 )
            && sales[Purchase_Date] < PYend + 1
    )
```
 
Margin change in percentage points rather than relative growth:
 
```dax
Gross Margin YoY% =
VAR currentmargin = [Gross Margin YTD]
VAR previousmargin = [Gross Margin PYTD]
RETURN
    IF (
        NOT ISBLANK ( currentmargin ) && NOT ISBLANK ( previousmargin ),
        ( currentmargin - previousmargin ) * 100
    )
```
 
## Tools used
 
- **Power BI Desktop**: data modelling and report design
- **Power Query**: loading and typing data from Excel
- **DAX**: time intelligence and KPI measures
 
## How to run
 
1. Install [Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/desktop).
2. Clone or download this repository.
3. Open `Decathlon_RETAILPERFORMACE_Dashboard.pbit`.
4. The template expects `sales.xlsx`, `products.xlsx` and `store.xlsx`. In **Transform data**, edit the `Source` step of each query to point to your copies of these files.
5. Select **Close & Apply**.
 
The template holds the model and report layout, not the data.
 
