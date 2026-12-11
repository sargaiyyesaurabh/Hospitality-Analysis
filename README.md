# AtliQ Grands Hospitality Analysis
## Problem Statement
AtliQ Grands owns multiple five-star hotels across Mumbai, Delhi, Bengaluru, and Hyderabad and has been a key player in the Indian hospitality industry for over 20 years. However, due to competitive market strategies and ineffective decision-making, the company has experienced a decline in market share and revenue across both its Luxury and Business hotel categories.
To regain market leadership and optimize revenue, AtliQ Grands revenue management team integrated Business & Data Intelligence into their decision-making process-partnering with external data analysts to extract actionable insights from historical booking and revenue data.
## Project Objective
This report is designed to:
1) Provide data-driven insights to help AtliQ Grands recover lost market share.
2) Analyze historical trends in revenue, bookings, occupancy and customer ratings.
3) Identify key areas for improvement in pricing, demand forecasting and guest experience.
4) Support management in making strategic business decisions based on real data.
## Tools & Skills Used
* **Power BI Desktop:** Built an interactive, multi-page report (Executive View, Revenue View, and Booking & Occupancy View) with custom navigation buttons and dynamic slicers.
* **DAX (Data Analysis Expressions):** Created custom KPI measures including **RevPAR**, **ADR**, **Occupancy %**, **Realisation %**, **Cancellation %**, and **Net Revenue Lost**.
* **Power Query & Data Modeling:** Cleaned raw hospitality datasets, standardized date and room class tables, and built a star-schema data model.
* **Data Visualization & Storytelling:** Designed executive KPI cards, decomposition visuals, and trend charts to highlight revenue leakage and booking behavior.

## Dashboard :
<img width="1265" height="747" alt="Executive" src="https://github.com/user-attachments/assets/18b22a31-724d-4683-bc39-5d89caad5e88" />
<img width="1265" height="750" alt="Revenue" src="https://github.com/user-attachments/assets/786ce59c-9a20-4190-9112-edc3301b9e00" />
<img width="1265" height="750" alt="B O" src="https://github.com/user-attachments/assets/f76a760f-6113-4950-8526-8e52ebd480ff" />


## Insights from the Dashboard

### 1. Executive View
* **Overall Performance:** AtliQ Grands generated **1.69 billion** in total revenue across **132,939 total bookings**, achieving an overall occupancy rate of **57.79%**, an Average Daily Rate (ADR) of **12.70K**, and a RevPAR of __7,337__.
* **Revenue by Category:** **Luxury** properties drove the majority of the business at **61.62%** of total revenue, while **Business** properties accounted for **38.38%**.
* **Weekend vs. Weekday Demand:** Weekend stays outperformed weekdays with higher occupancy (**62.64%** vs. **55.85%**) and higher RevPAR (**7,971.63** vs. **7,082.53**), though ADR stayed nearly flat (~**12.7K**).
* **Top-Performing Properties:** **Atliq Exotica in Mumbai** led all properties with **117M** in revenue (Property ID 16559), followed by **Atliq Palace in Mumbai** at **100M** (Property ID 17563).
* **Booking Platform Efficiency:** Realisation percentage stayed consistent across all platforms (~**69.8% to 70.57%**), with **Logtrip** (**70.57%**) and **Journey** (**70.54%**) showing the highest realisation rates.
* **Weekly Stability:** Key metrics (RevPAR, ADR, and Occupancy %) remained steady from **Week 19 to Week 31**, indicating flat performance without significant growth spikes.

### 2. Revenue View
* **Revenue & Cancellation Loss:** While AtliQ Grands generated **1.69 billion** in realized revenue (with a Revenue Per Successful Booking of **12,696**), the company lost **295M** in net revenue due to cancellations and no-shows.
* **Revenue by City:** **Mumbai** was the largest revenue contributor at **661M**, followed by **Bangalore** (**415M**), **Hyderabad** (**321M**), and **Delhi** (**291M**).
* **Revenue by Room Class:** **Elite** rooms generated the highest revenue at **554M**, outperforming **Premium** (**456M**), **Presidential** (**372M**), and **Standard** (**306M**) rooms.
* **Booking Platform Contribution:** **Others** and **MakeYourTrip** were the top revenue-driving booking channels, far outpacing direct online and direct offline bookings.
* **Weekday vs. Weekend Revenue:** **Weekdays** accounted for **68.96%** (**1,163.93M**) of total revenue due to having more days in the week, while **Weekends** contributed **31.04%** (**523.96M**).
* **Revenue Leakage Hotspots:** **Mumbai** experienced the highest net revenue loss at **115M**, with **Elite** rooms across all cities accounting for the largest share of lost revenue (**97M** out of **295M**).
* **Monthly Trends:** Monthly revenue dipped in **June** (around **550M**) compared to **May** (~**585M**) before rebounding slightly in **July**, whereas Revenue Per Successful Booking climbed steadily from May to July.1

### 3. Booking & Occupancy (B & O) View
* **Capacity & Booking Metrics:** Out of **230K total room capacity**, AtliQ Grands recorded **133K total bookings**, with a **24.84% cancellation rate** and a **5.02% no-show rate**.
* **Platform Share:** Third-party channels dominated bookings, led by **Others** (**40.9%**) and **MakeYourTrip** (**20.0%**), while **Direct Online** (**9.9%**) and **Direct Offline** (**5.0%**) represented less than **15%** combined.
* **Category Demand by City:** **Luxury** properties outperformed **Business** properties in successful bookings across all cities, particularly in **Mumbai** (**26.8K** Luxury vs. **16.1K** Business) and **Hyderabad** (**23.2K** vs. **11.2K**), while **Delhi** had the most balanced split (**12.2K** vs. **11.7K**).
* **Room Class Volume:** **Elite** rooms recorded the highest booking volume across every city (led by **Mumbai** at **17K** and **Bangalore** at **12K**), whereas **Presidential** suites had the lowest volume (**5K–6K** per city).
* **Occupancy by Day Type:** Weekend occupancy outperformed weekday occupancy across every city, with **Delhi** achieving the highest rates for both weekends (**65.43%**) and weekdays (**58.45%**), while **Bangalore** had the lowest weekday occupancy (**53.69%**).
* **Monthly & Weekly Trends:** Total successful bookings declined slightly from **46K** in **May** to **44K** in **June** and **43K** in **July**, while weekly bookings and cancellations fluctuated steadily within a narrow band across **Weeks 19 to 31**.

---

## Key Recommendations
* **Reduce Cancellation Leakage:** Introduce stricter cancellation windows or partial non-refundable deposits for **Elite** rooms and **Mumbai** properties to curb the **295M** revenue loss.
* **Implement Dynamic Pricing:** Adjust room rates dynamically between weekdays and weekends—especially in high-occupancy cities like **Delhi**—to capture more revenue during peak weekend demand.
* **Boost Direct Bookings:** Offer loyalty perks or direct-booking discounts on the AtliQ website to reduce heavy reliance on third-party aggregators (**Others** and **MakeYourTrip** make up over **60%** of bookings).
* **Target Weekday Corporate Stays:** Launch B2B corporate partnerships in **Bangalore** and **Mumbai** to lift mid-week occupancy above **55%**.

