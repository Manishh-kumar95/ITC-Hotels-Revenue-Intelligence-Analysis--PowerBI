# 🏨 ITC Hotels Revenue Intelligence Dashboard: Power BI Analysis
![Power BI](https://img.shields.io/badge/Power_BI-Pro-yellow?style=for-the-badge&logo=powerbi)
![Data Analysis](https://img.shields.io/badge/Data_Analysis-End--to--End-blue?style=for-the-badge)
![DAX](https://img.shields.io/badge/Language-DAX-orange?style=for-the-badge&logo=powerquery)
## 🎯 Project Goal & Overview
This is a complete end-to-end data analytics project for ITC Hotels, designed to solve their reporting and revenue problems. The primary goal was to replace old, static spreadsheets with a live, interactive Power BI dashboard. This provided managers with a single "Command Center" to see exactly where they are making money and where they are losing it.

## 💼 Business Objectives & Problem Solved
The project aimed to maximize Revenue, reduce Cancellations, and Optimize Capacity.

### Key Business Problems Addressed:
* **Hidden Financial Leaks:** Management realized the massive financial impact of cancellations, which totalled nearly **₹200 Million INR**.
* **Pricing Inefficiency:** They lacked visibility into RevPAR (Revenue Per Available Room).
* **Product Confusion:** They couldn't easily identify which specific room type was the true "profit driver".

---

## 🛠️ Tools & Technologies Used
* **Microsoft Power BI:** The primary tool used to build the visualizations and final dashboard interface.
* **Power Query:** Used for cleaning raw data, fixing messy date formats, and merging different files (Data Washing Machine).
* **DAX (Data Analysis Expressions):** The coding language used to create custom formulas for complex metrics like "Revenue Growth %" and "Cancellation Rate".
* **Star Schema Modeling:** A design technique used to organize the data tables efficiently, ensuring the dashboard runs fast and filters accurately.

---

## 🔍 Key Business Insights & Findings
The comprehensive 4-page report provided clear, data-driven answers that directly impact profitability.

1.  **The "Elite" Cash Cow:** The **"Elite"** category generates the most total revenue (**560 Million**) despite "Standard" rooms being booked more often.
2.  **Cancellation Crisis:** A massive **24.8%** of potential revenue is lost to cancellations. The total Lost Revenue was quantified at **₹199.18 Million**.
3.  **Occupancy & Pricing:** The overall Occupancy rate is low (**57.87%**), which suggests the hotel is pricing itself out of the market on slow days, despite a high Average Daily Rate (ADR).
4.  **Actionable Insight:** Third-party apps (like Logtrip) had significantly higher cancellation rates than direct website bookings.

---

## 📁 Data Model & Tables
The project utilized a Star Schema architecture.

* **bookings.csv (Fact):** The main transactional table representing every booking.
* **hotels.csv (Dimension):** A reference list of all hotel properties, including their city and category.
* **rooms.csv (Dimension):** A dictionary that translates technical codes (like "RT1") into readable room names.
* **occupancy.csv (Fact/Bridge):** Tracks how many rooms were available vs. successfully booked for every single day.

---

## 🧠 Learning Outcomes
* **Complex Logic:** Solved the difficult challenge of calculating `Occupancy %` due to the granularity mismatch between daily capacity and multi-day bookings.
* **Mastered DAX:** Learned to write advanced formulas for hospitality-specific metrics like RevPAR and Cancellation Rate.
* **Model Architecture:** Reinforced the importance of a well-designed Star Schema as the foundation for accurate and fast reporting.

---


**[View Live Power BI Dashboard Here](https://app.powerbi.com/view?r=eyJrIjoiYzVlOTEzMjEtOGUwNi00MTFjLWFkYTAtM2JjYjc5NWQ0NzE1IiwidCI6IjRhNjI0YmFlLTg0NzItNGZmZi1iNWJhLTk1YzJmNjg3Y2U1NiJ9)**
