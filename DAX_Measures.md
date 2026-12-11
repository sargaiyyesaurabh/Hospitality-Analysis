# Dax Measures & Calculated Columns

## Calculated Columns

| Sr.No | Calculated Column Name | Dax Formula | Description |
|  :--- |          :---          | :---        | :---        |
|  1    |   wn                   | WEEKNUM(dim_date[date]) | To get the week number from the corresponding date |
|  2    |   day type             | var wkd = WEEKDAY(dim_date[date]) return IF(wkd>5,"Weekend", "Weekday") | Based on the feedback from stakeholder, we consider Friday and Saturday as weekend and weekdays from Sunday to Thurdsay. In PowerBI, Sunday weekday number is 1, Monday is 2 and so on. So, if weekday number is greater than 5, then weekend or else weekday |

## Measures

| Sr.No | Measures | Dax Formula | Description |
|  |  |  |  |


Revenue = SUM(fact_bookings[revenue_realized])
