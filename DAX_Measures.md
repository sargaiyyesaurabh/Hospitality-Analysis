# Dax Measures & Calculated Columns

## Calculated Columns

| Sr.No | Calculated Column Name | Dax Formula | Description |
|  :--- |          :---          | :---        | :---        |
|  1    |   wn                   | WEEKNUM(dim_date[date]) | To get the week number from the corresponding date |
|  2    |   day type             | VAR wkd = WEEKDAY(dim_date[date],1) <br> RETURN IF(wkd>5,"Weekend", "Weekday") | Based on the feedback from stakeholder, we consider Friday and Saturday as weekend and weekdays from Sunday to Thurdsay. In PowerBI, Sunday weekday number is 1, Monday is 2 and so on. So, if weekday number is greater than 5, then weekend or else weekday |

## Measures

| Sr.No | Measures | Dax Formula | Description |         
| :--- | :--- | :--- | :--- |
| 1 | Revenue | SUM(fact_bookings[revenue_realized]) | To get the total revenue_realized. |
| 2 | Total Bookings | COUNT(fact_bookings[booking_id]) | To get the total number of bookings happened. |
| 3 | Total Capacity | SUM(fact_aggregated_bookings[capacity]) | To get the total capacity of rooms present in hotels. |
| 4 | Total Successful Bookings | SUM(fact_aggregated_bookings[successful_bookings]) | To get the total succesful bookings happened for all hotels. |
| 5 | Occupancy % | DIVIDE([Total Successful Bookings],[Total Capacity],0) | Occupancy means total successful bookings happened to the total rooms available(capacity). |
| 6 | Average Rating | AVERAGE(fact_bookings[ratings_given]) | Get the average ratings given by the customers. |
| 7 | No of days | DATEDIFF(MIN(dim_date[date]),MAX(dim_date[date]),DAY)+1 | To get the total number of days present in the data.In our case, we have data from May to July. So 92 days. |
| 8 | Total cancelled bookings | CALCULATE([Total Bookings],fact_bookings[booking_status]="Cancelled") | To get the"Cancelled" bookings out of all Total bookings happened. |
| 9 | Cancellation % | DIVIDE([Total cancelled bookings],[Total Bookings]) | calculating the cancellation percentage. |
| 10 | Total Checked Out | CALCULATE([Total Bookings],fact_bookings[booking_status]="Checked Out") | To get the successful 'Checked out' bookings out of all Total bookings happened. |
| 11 | Total no show bookings | CALCULATE([Total Bookings],fact_bookings[booking_status]="No Show") | To get the"No Show" bookings out of all Total bookings happened<br>("No show" means those customers who neither cancelled nor attend to their booked rooms.) |
| 12 | No Show rate % | DIVIDE([Total no show bookings],[Total Bookings]) | Calculating the no show percentage. |
| 13 | Booking % by Platform | DIVIDE([Total Bookings],CALCULATE([Total Bookings], ALL(fact_bookings[booking_platform]))) | To show the percentage contribution of each booking platform for bookings in hotels.<br>We have booking platforms like makeyourtrip, logtrip, tripster etc). |
| 14 | Booking % by Room class | DIVIDE([Total Bookings],<br>CALCULATE([Total Bookings],<br>ALL(dim_rooms[room_class])))*100 | To show the percentage contribution of each room class over total rooms booked.<br>We have room classes like Standard, Elite, Premium, Presidential. |
| 15 | ADR  | DIVIDE( [Revenue], [Total Bookings],0) | It is the ratio of revenue to the total rooms booked/sold.It is the measure of the average paid for rooms sold in a given time period. |
| 16 | Realisation % | 1- ([Cancellation %]+[No Show rate %]) | It is nothing but the succesful "checked out" percentage over all bookings happened. |
| 17 | RevPAR | DIVIDE([Revenue],[Total Capacity]) | RevPAR represents the revenue generated per available room, whether or not they are occupied. RevPAR helps hotels measure their revenue generating performance to accurately price rooms. RevPAR can help hotels measure themselves against other properties or brands. |
| 18 | DBRN | DIVIDE([Total Bookings], [No of days]) | This metrics tells on average how many rooms are booked for a day considering a time period. |
| 19 | DSRN | DIVIDE([Total Capacity], [No of days]) | This metrics tells on average how many rooms are ready to sell for a day considering a time period. |
| 20 | DURN | DIVIDE([Total Checked Out],[No of days]) | This metric tells on average how many rooms are succesfully utilized by customers for a day considering a time period. |
| 21 | Revenue WoW change % | VAR selv = IF(HASONEFILTER(dim_date[wn]),SELECTEDVALUE(dim_date[wn]),MAX(dim_date[wn])) <br> VAR revcw = CALCULATE([Revenue],dim_date[wn]= selv) <br> VAR revpw =  CALCULATE([Revenue],FILTER(ALL(dim_date),dim_date[wn]= selv-1)) <br> RETURN <br> DIVIDE(revcw,revpw,0)-1 | To get the revenue change percentage week over week. <br> Here, <br> revcw  for current week <br> revpw for previous week |
| 22 | Occupancy WoW change % | VAR selv = IF(HASONEFILTER(dim_date[wn]),SELECTEDVALUE(dim_date[wn]),MAX(dim_date[wn])) <br> VAR revcw = CALCULATE([Occupancy %],dim_date[wn]= selv) <br> VAR revpw =  CALCULATE([Occupancy %],FILTER(ALL(dim_date),dim_date[wn]= selv-1)) <br> RETURN <br> DIVIDE(revcw,revpw,0)-1 | To get the occupancy change percentage week over week. <br> Here, <br> revcw  for current week <br> revpw for previous week |
| 23 |  |  |  |
| 24 |  |  |  |
| 25 |  |  |  |
| 26 |  |  |  |
| 27 |  |  |  |

