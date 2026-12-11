# Dax Measures & Calculated Columns

## Calculated Columns

| Sr.No | Calculated Column Name | Dax Formula | Description |
|  :--- |          :---          | :---        | :---        |
|  1    |   wn                   | WEEKNUM(dim_date[date]) | To get the week number from the corresponding date |
|  2    |   day type             | VAR wkd = WEEKDAY(dim_date[date],1) <br> RETURN IF(wkd>5,"Weekend", "Weekday") | Based on the feedback from stakeholder, we consider Friday and Saturday as weekend and weekdays from Sunday to Thurdsay. In PowerBI, Sunday weekday number is 1, Monday is 2 and so on. So, if weekday number is greater than 5, then weekend or else weekday |

## Measures

| Sr.No | Measures | Dax Formula | Description |         
| :--- | :--- | :--- | :--- |
| 1 | Revenue | SUM(fact_bookings[revenue_realized]) | To get the total revenue_realized |
| 2 | Total Bookings | COUNT(fact_bookings[booking_id]) | To get the total number of bookings happened |
| 3 | Total Capacity | SUM(fact_aggregated_bookings[capacity]) | To get the total capacity of rooms present in hotels |
| 4 | Total Successful Bookings | SUM(fact_aggregated_bookings[successful_bookings]) | To get the total succesful bookings happened for all hotels |
| 5 | Occupancy % | DIVIDE([Total Successful Bookings],[Total Capacity],0) | Occupancy means total successful bookings happened to the total rooms available(capacity) |
| 6 | Average Rating | AVERAGE(fact_bookings[ratings_given]) | Get the average ratings given by the customers |
| 7 | No of days | DATEDIFF(MIN(dim_date[date]),MAX(dim_date[date]),DAY)+1 | To get the total number of days present in the data.
In our case, we have data from May to July. So 92 days. |
| 8 | Total cancelled bookings | CALCULATE([Total Bookings],fact_bookings[booking_status]="Cancelled") | To get the"Cancelled" bookings out of all Total bookings happened |
| 9 | Cancellation % | DIVIDE([Total cancelled bookings],[Total Bookings]) | calculating the cancellation percentage |
| 10 | Total Checked Out | CALCULATE([Total Bookings],fact_bookings[booking_status]="Checked Out") | To get the successful 'Checked out' bookings out of all Total bookings happened |
| 11 | Total no show bookings | CALCULATE([Total Bookings],fact_bookings[booking_status]="No Show") | To get the"No Show" bookings out of all Total bookings happened <br> ("No show" means those customers who neither cancelled nor attend to their booked rooms) |
| 12 |  |  |  |
| 13 |  |  |  |
| 14 |  |  |  |
| 15 |  |  |  |
| 16 |  |  |  |
| 17 |  |  |  |
| 18 |  |  |  |
| 19 |  |  |  |
| 20 |  |  |  |
| 21 |  |  |  |
| 22 |  |  |  |
| 23 |  |  |  |
| 24 |  |  |  |
| 25 |  |  |  |
| 26 |  |  |  |
| 27 |  |  |  |

