# Hands-On 2: Data Modeling & Reporting

**Duration:** 30 minutes
**Prerequisite:** Hands-On 1 completed (4 tables loaded: Sales, Customer, Product, Date)

---

## Learning Objectives

- Inspect and verify a **star schema** in the Model view
- Create relationships correctly (cardinality, filter direction)
- Hide technical columns from the report view
- Write a first measure
- Build a report that matches a target layout

---

## Task 1 — Verify the Star Schema

### Background

A **star schema** has one (or more) **fact table** in the center, surrounded by **dimension tables**:

- **Fact:** numeric, transactional, many rows (e.g. `Sales`)
- **Dimension:** descriptive, categorical, fewer rows (e.g. `Customer`, `Product`, `Date`)

Relationships go **from dimension (1) → fact (many)**, with the filter direction flowing **from dimension to fact**.

> **Why this matters:** Power BI's engine (VertiPaq) is optimized for star schemas. A flat table or snowflake will work — but performance and DAX simplicity drop fast as the model grows.

---

### Tasks

1. Switch to the **Model view** (left sidebar, third icon).

2. Arrange the tables so `Sales` is in the middle, with `Customer`, `Product`, and `Date` around it.

3. **Check the relationships.** Power BI auto-detects some — verify each one:

   | From (Dimension) | Column | To (Fact: Sales) | Column | Cardinality | Direction |
   |---|---|---|---|---|---|
   | Customer | CustomerKey | Sales | CustomerKey | 1 : * | Single → |
   | Product | ProductKey | Sales | ProductKey | 1 : * | Single → |
   | Date | DateKey | Sales | OrderDateKey | 1 : * | Single → |

4. **Fix or create** any missing or wrong relationships:
   - Double-click a relationship to edit it
   - Drag a column from one table to another to create one
   - **Delete** any auto-created relationship that doesn't match the table above

5. **Hide key columns from the report view.** In the Model view, right-click each foreign key column → *Hide in Report View*:
   - `Sales[CustomerKey]`, `Sales[ProductKey]`, `Sales[OrderDateKey]`, `Sales[DueDateKey]`, `Sales[DeliveryDateKey]`
   - `Customer[CustomerKey]`, `Product[ProductKey]`, `Date[DateKey]`

   > **Why:** Users should slice by `Customer[Country]` or `Product[Brand]`, never by a numeric key. Hiding keys prevents mistakes and keeps the field list clean.

6. **Mark the Date table.** Right-click on `Date` table → *Mark as date table* → choose the `Date` column.

   > **Why:** Required for time-intelligence functions (`SAMEPERIODLASTYEAR`, `DATESYTD`, etc.) to work correctly.

---

### Checkpoint — what your model should look like

```
              ┌──────────┐
              │   Date   │
              └────┬─────┘
                   │ 1
                   │
                   ▼ *
┌──────────┐   ┌──────────┐   ┌──────────┐
│ Customer │──▶│  Sales   │◀──│ Product  │
└──────────┘ * └──────────┘ * └──────────┘
        1                         1
```

All arrows point **into** Sales. Single direction. No bidirectional filters.

---

## Task 2 — Write a Measure (3 min)

In the **Report view** or **Model view**:

1. Right-click on the `Sales` table → *New measure*
2. Enter:

```dax
Total Sales = SUMX(Sales, Sales[Net Price] * Sales[Quantity])
```

3. Format the measure: select it → *Measure tools* ribbon → *Format: Currency* → *0 decimals*

> **Why `SUMX` and not `SUM`?** There's no pre-calculated revenue column. We compute it row by row in the fact table. This is the most common pattern in real-world models — fact tables rarely store the values you actually need.

> **Best practice:** Create a dedicated **"_Measures"** table (Home → Enter Data → empty table named `_Measures`), move all measures there. Keeps the field list clean. *Optional for this exercise — show only if time allows.*

---

## Part 3 — Build the Report

Build a report page that matches the layout below.

### Target layout

> 📷 **[SCREENSHOT PLACEHOLDER — INSERT REPORT MOCKUP HERE]**

### Required elements

*(Trainer: adjust this list to match the screenshot you'll insert.)*

1. **KPI Cards (top row):**
   - Total Sales
   - Total Quantity (`SUM(Sales[Quantity])`)
   - Distinct Customers (`DISTINCTCOUNT(Sales[CustomerKey])`)

2. **Bar chart:** Total Sales by `Product[Brand]`
   - Sort descending by Total Sales
   - Top 10 only (use the visual filter pane)

3. **Line chart:** Total Sales over time
   - Axis: `Date[Calendar Year Month]` (or `Date[Date]` for finer granularity)
   - Y-axis: Total Sales

4. **Map or column chart:** Total Sales by `Customer[Country]`

5. **Slicers (top or side):**
   - `Date[Calendar Year]`
   - `Product[Brand]`

### Build tips

- **Cards:** Insert *Card* visual → drag measure into "Fields"
- **Bar chart:** Insert *Stacked bar chart* → Y-axis = `Brand`, X-axis = `Total Sales`
- **Top 10 filter:** Select the visual → Filters pane → on the `Brand` filter, set type *Top N*, value 10, by *Total Sales*
- **Slicer:** Insert *Slicer* visual → drag the field in. For Calendar Year, switch slicer style to *Dropdown* (icon at top-right of the slicer)
- **Format once, copy:** Format one card with the colors/font you want, then Ctrl+C / Ctrl+V to duplicate. Use *Format painter* (paintbrush icon) to copy formatting between visuals.

---

## Bonus Task

1. **Add a YoY measure** and place it next to Total Sales:

```dax
Total Sales PY =
CALCULATE([Total Sales], SAMEPERIODLASTYEAR(Date[Date]))

Total Sales YoY % =
DIVIDE([Total Sales] - [Total Sales PY], [Total Sales PY])
```

   Format `Total Sales YoY %` as percentage.

2. **Open the Performance Analyzer:** *View ribbon → Performance Analyzer → Start Recording → Refresh Visuals.* Look at how long each visual takes. Which is the slowest?

3. **Add a drillthrough page** for `Product[Brand]`: create a new page, set up Drillthrough on `Brand`, add detail visuals. Right-click any brand on the main page → *Drill through*.

