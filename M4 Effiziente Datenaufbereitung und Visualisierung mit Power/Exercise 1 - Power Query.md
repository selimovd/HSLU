# Hands-On 1: Power Query — Loading & Transforming Data

**Duration:** 30 minutes
**Tools:** Power BI Desktop (Windows) or Dataflow Gen2 / Power Query Online (Mac users)

---

## Learning Objectives

- Use the **Web Connector** to load data directly from a URL
- Set data types correctly (and understand the **Locale trap**)
- Replace values, combine columns, create conditional columns
- Hide / remove columns to keep the model clean
- Understand: every action = one step in **Applied Steps** (= M code)

---

## Setup

All four CSV files are hosted on GitHub. Use the **following** URLs to load the CSV files:

```
https://raw.githubusercontent.com/selimovd/HSLU/main/Sales.csv
https://raw.githubusercontent.com/selimovd/HSLU/main/Customer.csv
https://raw.githubusercontent.com/selimovd/HSLU/main/Product.csv
https://raw.githubusercontent.com/selimovd/HSLU/main/Date.csv
```

**Power BI Desktop:** *Get Data → Web → paste URL*
**Dataflow Gen2 / Power Query Online:** *Get data → Text/CSV → From web*

---

## Task 1 — Load Sales

> Load `Sales.csv` via the **Web Connector** into Power Query.
> Make sure `Order Date` has the data type *Date*, and `Quantity`, `Unit Price`, `Net Price` are numeric types (Whole Number / Decimal Number).

**Tips:**
- Power Query auto-detects types — but don't trust it blindly.
- Look at the **Applied Steps** pane on the right. Each click = one step. Click on each step to see how the table evolves.

---

## Task 2 — Transform Customer (10 min) — *the core exercise*

> Load `Customer.csv` and apply the following transformations:
>
> 1. **Replace values** in column `Marital Status`: `M` → `Married`, `S` → `Single`
> 2. **Combine columns:** create a new column `Full Name` = `Title` + space + `Name`
> 3. **Conditional column** `Income Category` based on `Yearly Income`:
>    - `< 30000` → `Low`
>    - `30000 – 70000` → `Medium`
>    - `> 70000` → `High`
> 4. **Remove columns:** `Address Line 1`, `Address Line 2`, `Phone`
> 5. Set `Birth Date` to data type *Date*

**⚠️ Watch out:** `Birth Date` is in the format `22.07.2013` (DD.MM.YYYY). When you change the type to *Date*, it will likely fail because the default locale is *English (United States)*.
→ Use **Right-click on column → Change Type → Using Locale → German (Germany)**.

> **Lesson:** The default locale comes from your operating system, not from the file. In production, this is the #1 cause of broken scheduled refreshes when the gateway server uses a different language than the developer's laptop.

---

## Task 3 — Clean Product (5 min) — *short*

> Load `Product.csv`.
>
> 1. Remove the column `Product Description` (large text, rarely needed → costs memory)
> 2. Set `Available Date` to data type *Date*
> 3. Filter the table to `Status = "On"`

> **Lesson:** Filter as **early as possible** = Query Folding stays intact = less data loaded into the model.

---

## Task 4 — Date table (5 min) — *quick win*

> Load `Date.csv`.
>
> 1. Set the column `Date` to data type *Date*
> 2. Load it into the model

---

## Bonus Task

> 1. Open the **Advanced Editor** on one of your queries. This is the M code behind your clicks. Try changing `Married` to something else directly in the code and confirm.
> 2. In the query list, **right-click on `Date.csv` → uncheck "Enable load"**, then re-enable. This is how you build *staging queries* that exist only in Power Query without bloating the model.
> 3. **Reorder the Applied Steps:** drag the *"Removed Columns"* step before *"Changed Type"*. Does it still work? Why or why not?

---

# Solutions (M code)

These are the M scripts that the **Advanced Editor** should produce after the clicks. Replace `<URL>` with the actual GitHub raw URL.

## Solution 1 — Sales

```m
let
    Source = Csv.Document(
        Web.Contents("https://raw.githubusercontent.com/<user>/<repo>/main/Sales.csv"),
        [Delimiter=",", Columns=19, Encoding=65001, QuoteStyle=QuoteStyle.Csv]
    ),
    PromotedHeaders = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    ChangedType = Table.TransformColumnTypes(PromotedHeaders, {
        {"OnlineSalesKey", Int64.Type},
        {"StoreKey", Int64.Type},
        {"ProductKey", Int64.Type},
        {"CustomerKey", Int64.Type},
        {"Order Date", type date},
        {"Due Date", type date},
        {"Delivery Date", type date},
        {"Quantity", Int64.Type},
        {"Unit Price", type number},
        {"Unit Discount", type number},
        {"Unit Cost", type number},
        {"Net Price", type number}
    })
in
    ChangedType
```

---

## Solution 2 — Customer

```m
let
    Source = Csv.Document(
        Web.Contents("https://raw.githubusercontent.com/<user>/<repo>/main/Customer.csv"),
        [Delimiter=",", Columns=25, Encoding=65001, QuoteStyle=QuoteStyle.Csv]
    ),
    PromotedHeaders = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),

    // 1. Replace values in Marital Status
    ReplacedM = Table.ReplaceValue(PromotedHeaders, "M", "Married", Replacer.ReplaceText, {"Marital Status"}),
    ReplacedS = Table.ReplaceValue(ReplacedM, "S", "Single", Replacer.ReplaceText, {"Marital Status"}),

    // 2. Combine Title + Name into Full Name
    AddedFullName = Table.AddColumn(ReplacedS, "Full Name",
        each Text.Combine({[Title], [Name]}, " "), type text),

    // 3. Conditional column Income Category
    AddedIncomeCategory = Table.AddColumn(AddedFullName, "Income Category",
        each if [Yearly Income] < 30000 then "Low"
             else if [Yearly Income] <= 70000 then "Medium"
             else "High", type text),

    // 4. Remove unwanted columns
    RemovedColumns = Table.RemoveColumns(AddedIncomeCategory,
        {"Address Line 1", "Address Line 2", "Phone"}),

    // 5. Type changes — note the locale "de-DE" for Birth Date
    ChangedTypeWithLocale = Table.TransformColumnTypes(RemovedColumns,
        {{"Birth Date", type date}}, "de-DE"),

    ChangedType = Table.TransformColumnTypes(ChangedTypeWithLocale, {
        {"CustomerKey", Int64.Type},
        {"Yearly Income", type number},
        {"Date First Purchase", type date}
    }, "de-DE")
in
    ChangedType
```

**Key line — the locale fix:**

```m
Table.TransformColumnTypes(RemovedColumns, {{"Birth Date", type date}}, "de-DE")
```

The third argument `"de-DE"` is what the UI calls *"Using Locale"*. Without it, `22.07.2013` fails because Power Query expects `MM/DD/YYYY`.

---

## Solution 3 — Product

```m
let
    Source = Csv.Document(
        Web.Contents("https://raw.githubusercontent.com/<user>/<repo>/main/Product.csv"),
        [Delimiter=",", Columns=19, Encoding=65001, QuoteStyle=QuoteStyle.Csv]
    ),
    PromotedHeaders = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),

    // 1. Remove Product Description
    RemovedDescription = Table.RemoveColumns(PromotedHeaders, {"Product Description"}),

    // 2. Set Available Date to date
    ChangedType = Table.TransformColumnTypes(RemovedDescription, {
        {"ProductKey", Int64.Type},
        {"Unit Cost", type number},
        {"Unit Price", type number},
        {"Available Date", type datetimezone}
    }),
    DateOnly = Table.TransformColumnTypes(ChangedType, {{"Available Date", type date}}),

    // 3. Filter Status = "On"
    FilteredOn = Table.SelectRows(DateOnly, each [Status] = "On")
in
    FilteredOn
```


## Solution 4 — Date

```m
let
    Source = Csv.Document(
        Web.Contents("https://raw.githubusercontent.com/<user>/<repo>/main/Date.csv"),
        [Delimiter=",", Columns=26, Encoding=65001, QuoteStyle=QuoteStyle.Csv]
    ),
    PromotedHeaders = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    ChangedType = Table.TransformColumnTypes(PromotedHeaders, {
        {"Date", type date},
        {"DateKey", Int64.Type},
        {"Calendar Year Number", Int64.Type}
    })
in
    ChangedType
```

