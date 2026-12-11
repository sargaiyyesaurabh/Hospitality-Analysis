# Dax Measures & Calculated Columns

## Calculated Columns

| Sr.No | Calculated Column Name | Dax Formula | Description |
|  :--- |          :---          | :---        | :---        |
|  1    |   wn                   | WEEKNUM(dim_date[date]) | To get the week number from the corresponding date |



Revenue = SUM(fact_bookings[revenue_realized])
