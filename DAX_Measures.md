# DAX measures: Feezat Electronics Report

All measures live in the `KPIs` table of `Feezat_Electronics_Report.pbix`. Relationships: Sales to Products on `ProductKey` and Sales to Country on `StoreKey`, both many-to-one with single-direction filtering, plus a Dates table for the time measures.

## Measures (21)

### Total Sales
Quantity on each order line times the product's USD unit price, summed.

```dax
SUMX(
    Sales, 
    Sales[Quantity] * RELATED(Products[Unit price USD])
)
```

### Qty Sold
Total units sold.

```dax
SUM(Sales[Quantity])
```

### Profit
Sales minus cost.

```dax
[Total Sales]-[Total Cost]
```

### Total Cost
Quantity times the product's USD unit cost, summed.

```dax
SUMX(
    Sales, 
    Sales[Quantity] * RELATED(Products[Unit Cost USD])
)
```

### Total Orders
Distinct order numbers, so an order with several lines counts once.

```dax
DISTINCTCOUNT(Sales[Order Number])
```

### vs Last Year Sales
Sales compared with the same period one year earlier, shown as an arrow and a percentage. Returns 0.0% when there is no earlier period.

```dax
VAR _CM = [Total Sales]
VAR _PM = 
    CALCULATE(
        [Total Sales],
        DATEADD('Dates'[Date], -1, YEAR)
    )
VAR _perc = DIVIDE(_CM - _PM, _PM, 0)
VAR _format = 
    SWITCH(
        TRUE(),
        _perc > 0, UNICHAR(11165) & " " & FORMAT(_perc, "0.0%"),
        _perc < 0, UNICHAR(11167) & " " & FORMAT(_perc*-1, "0.0%"),
        FORMAT(_perc, "0.0%")
    )
RETURN
    _format
```

### vs Last Month Sales
Sales compared with the same period one month earlier, shown as an arrow and a percentage. Returns 0.0% when there is no earlier period.

```dax
VAR _CM = [Total Sales]
VAR _PM = 
    CALCULATE(
        [Total Sales],
        DATEADD('Dates'[Date], -1, MONTH)
    )
VAR _perc = DIVIDE(_CM - _PM, _PM, 0)
VAR _format = 
    SWITCH(
        TRUE(),
        _perc > 0, UNICHAR(11165) & " " & FORMAT(_perc, "0.0%"),
        _perc < 0, UNICHAR(11167) & " " & FORMAT(_perc*-1, "0.0%"),
        FORMAT(_perc, "0.0%")
    )
RETURN
    _format
```

### vs Last Year Profit
Profit compared with the same period one year earlier, shown as an arrow and a percentage. Returns 0.0% when there is no earlier period.

```dax
VAR _CM = [Profit]
VAR _PM = 
    CALCULATE(
        [Profit],
        DATEADD('Dates'[Date], -1, YEAR)
    )
VAR _perc = DIVIDE(_CM - _PM, _PM, 0)
VAR _format = 
    SWITCH(
        TRUE(),
        _perc > 0, UNICHAR(11165) & " " & FORMAT(_perc, "0.0%"),
        _perc < 0, UNICHAR(11167) & " " & FORMAT(_perc*-1, "0.0%"),
        FORMAT(_perc, "0.0%")
    )
RETURN
    _format
```

### vs Last Month Profit
Profit compared with the same period one month earlier, shown as an arrow and a percentage. Returns 0.0% when there is no earlier period.

```dax
VAR _CM = [Profit]
VAR _PM = 
    CALCULATE(
        [Profit],
        DATEADD('Dates'[Date], -1, MONTH)
    )
VAR _perc = DIVIDE(_CM - _PM, _PM, 0)
VAR _format = 
    SWITCH(
        TRUE(),
        _perc > 0, UNICHAR(11165) & " " & FORMAT(_perc, "0.0%"),
        _perc < 0, UNICHAR(11167) & " " & FORMAT(_perc*-1, "0.0%"),
        FORMAT(_perc, "0.0%")
    )
RETURN
    _format
```

### vs Last Year Qty Sold
Qty Sold compared with the same period one year earlier, shown as an arrow and a percentage. Returns 0.0% when there is no earlier period.

```dax
VAR _CM = [Qty Sold]
VAR _PM = 
    CALCULATE(
        [Qty Sold],
        DATEADD('Dates'[Date], -1, YEAR)
    )
VAR _perc = DIVIDE(_CM - _PM, _PM, 0)
VAR _format = 
    SWITCH(
        TRUE(),
        _perc > 0, UNICHAR(11165) & " " & FORMAT(_perc, "0.0%"),
        _perc < 0, UNICHAR(11167) & " " & FORMAT(_perc*-1, "0.0%"),
        FORMAT(_perc, "0.0%")
    )
RETURN
    _format
```

### vs Last Month Qty Sold
Qty Sold compared with the same period one month earlier, shown as an arrow and a percentage. Returns 0.0% when there is no earlier period.

```dax
VAR _CM = [Qty Sold]
VAR _PM = 
    CALCULATE(
        [Qty Sold],
        DATEADD('Dates'[Date], -1, MONTH)
    )
VAR _perc = DIVIDE(_CM - _PM, _PM, 0)
VAR _format = 
    SWITCH(
        TRUE(),
        _perc > 0, UNICHAR(11165) & " " & FORMAT(_perc, "0.0%"),
        _perc < 0, UNICHAR(11167) & " " & FORMAT(_perc*-1, "0.0%"),
        FORMAT(_perc, "0.0%")
    )
RETURN
    _format
```

### vs Last Year Order
Order compared with the same period one year earlier, shown as an arrow and a percentage. Returns 0.0% when there is no earlier period.

```dax
VAR _CM = [Total Orders]
VAR _PM = 
    CALCULATE(
        [Total Orders],
        DATEADD('Dates'[Date], -1, YEAR)
    )
VAR _perc = DIVIDE(_CM - _PM, _PM, 0)
VAR _format = 
    SWITCH(
        TRUE(),
        _perc > 0, UNICHAR(11165) & " " & FORMAT(_perc, "0.0%"),
        _perc < 0, UNICHAR(11167) & " " & FORMAT(_perc*-1, "0.0%"),
        FORMAT(_perc, "0.0%")
    )
RETURN
    _format
```

### vs Last Month Order
Order compared with the same period one month earlier, shown as an arrow and a percentage. Returns 0.0% when there is no earlier period.

```dax
VAR _CM = [Total Orders]
VAR _PM = 
    CALCULATE(
        [Total Orders],
        DATEADD('Dates'[Date], -1, MONTH)
    )
VAR _perc = DIVIDE(_CM - _PM, _PM, 0)
VAR _format = 
    SWITCH(
        TRUE(),
        _perc > 0, UNICHAR(11165) & " " & FORMAT(_perc, "0.0%"),
        _perc < 0, UNICHAR(11167) & " " & FORMAT(_perc*-1, "0.0%"),
        FORMAT(_perc, "0.0%")
    )
RETURN
    _format
```

### CF Last Year Sales
Conditional-format colour for the Sales card: Green if up on the previous year, Red if down, Grey if unchanged.

```dax
VAR _CM = [Total Sales]
VAR _PM = 
    CALCULATE(
        [Total Sales],
        DATEADD('Dates'[Date], -1, YEAR)
    )
VAR _perc = DIVIDE(_CM - _PM, _PM)
VAR _format = 
    SWITCH(
        TRUE(),
        _perc > 0, "Green",
        _perc < 0, "Red",
        "Grey"
    )
RETURN
    _format
```

### CF Last Year Profit
Conditional-format colour for the Profit card: Green if up on the previous year, Red if down, Grey if unchanged.

```dax
VAR _CM = [Profit]
VAR _PM = 
    CALCULATE(
        [Profit],
        DATEADD('Dates'[Date], -1, YEAR)
    )
VAR _perc = DIVIDE(_CM - _PM, _PM)
VAR _format = 
    SWITCH(
        TRUE(),
        _perc > 0, "Green",
        _perc < 0, "Red",
        "Grey"
    )
RETURN
    _format
```

### CF Last Year Qty Sold
Conditional-format colour for the Qty Sold card: Green if up on the previous year, Red if down, Grey if unchanged.

```dax
VAR _CM = [Qty Sold]
VAR _PM = 
    CALCULATE(
        [Qty Sold],
        DATEADD('Dates'[Date], -1, YEAR)
    )
VAR _perc = DIVIDE(_CM - _PM, _PM)
VAR _format = 
    SWITCH(
        TRUE(),
        _perc > 0, "Green",
        _perc < 0, "Red",
        "Grey"
    )
RETURN
    _format
```

### CF Last Year Orders
Conditional-format colour for the Orders card: Green if up on the previous year, Red if down, Grey if unchanged.

```dax
VAR _CM = [Total Orders]
VAR _PM = 
    CALCULATE(
        [Total Orders],
        DATEADD('Dates'[Date], -1, YEAR)
    )
VAR _perc = DIVIDE(_CM - _PM, _PM)
VAR _format = 
    SWITCH(
        TRUE(),
        _perc > 0, "Green",
        _perc < 0, "Red",
        "Grey"
    )
RETURN
    _format
```

### CF Last Month Sales
Conditional-format colour for the Sales card: Green if up on the previous month, Red if down, Grey if unchanged.

```dax
VAR _CM = [Total Sales]
VAR _PM = 
    CALCULATE(
        [Total Sales],
        DATEADD('Dates'[Date], -1, MONTH)
    )
VAR _perc = DIVIDE(_CM - _PM, _PM, 0)
VAR _format = 
    SWITCH(
        TRUE(),
        _perc > 0, "Green", 
        _perc < 0, "Red",
        "Grey"
    )
RETURN
    _format
```

### CF Last Month Qty Sold
Conditional-format colour for the Qty Sold card: Green if up on the previous month, Red if down, Grey if unchanged.

```dax
VAR _CM = [Qty Sold]
VAR _PM = 
    CALCULATE(
        [Qty Sold],
        DATEADD('Dates'[Date], -1, MONTH)
    )
VAR _perc = DIVIDE(_CM - _PM, _PM, 0)
VAR _format = 
    SWITCH(
        TRUE(),
        _perc > 0, "Green", 
        _perc < 0, "Red",
        "Grey"
    )
RETURN
    _format
```

### CF Last Month Profit
Conditional-format colour for the Profit card: Green if up on the previous month, Red if down, Grey if unchanged.

```dax
VAR _CM = [Profit]
VAR _PM = 
    CALCULATE(
        [Profit],
        DATEADD('Dates'[Date], -1, MONTH)
    )
VAR _perc = DIVIDE(_CM - _PM, _PM, 0)
VAR _format = 
    SWITCH(
        TRUE(),
        _perc > 0, "Green", 
        _perc < 0, "Red",
        "Grey"
    )
RETURN
    _format
```

### CF Last Month Orders
Conditional-format colour for the Orders card: Green if up on the previous month, Red if down, Grey if unchanged.

```dax
VAR _CM = [Total Orders]
VAR _PM = 
    CALCULATE(
        [Total Orders],
        DATEADD('Dates'[Date], -1, MONTH)
    )
VAR _perc = DIVIDE(_CM - _PM, _PM, 0)
VAR _format = 
    SWITCH(
        TRUE(),
        _perc > 0, "Green", 
        _perc < 0, "Red",
        "Grey"
    )
RETURN
    _format
```


## Notes

- Each "vs Last Month" and "vs Last Year" measure follows one pattern: `DATEADD` shifts the date filter back, `DIVIDE(..., ..., 0)` returns 0 when there is no earlier period, and `SWITCH` builds the arrow text.
- Because April is almost empty in the data, `vs Last Month` for May shows gains of 680% or more. See the README.
