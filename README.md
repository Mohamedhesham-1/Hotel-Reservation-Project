# 🏨 Hotel-Reservation-Project — Power BI Dashboard

> An interactive Power BI dashboard analyzing hotel reservation data across City & Resort hotels, covering booking behavior, customer segmentation, travel patterns, and room type performance.

---

## 📌 Project Overview

The hospitality industry generates massive amounts of booking data — but raw numbers alone don't drive decisions. This project transforms hotel reservation records into a multi-page Power BI dashboard that gives management a 360° view of performance across two hotel types, three years, and multiple guest segments.

The dashboard answers key business questions:
- **How is revenue and occupancy trending year over year?**
- **Which customer segments drive the most bookings — and cancellations?**
- **Where are guests coming from, and how are they booking?**
- **Which room types generate the most reservations and changes?**

---

## 📊 Key Metrics (2019 Snapshot)

| Metric | Value |
|---|---|
| Total Revenue | 16.22M |
| Avg Lead Time | 101 days |
| Repeated Guests | 3.05% |
| Avg Parking Per Day | 14.77 |
| Check-Out Rate | 63.59% |
| Cancellation Rate | 35.24% |
| No-Show Rate | 1.17% |
| Total Room Change % | 14.53% |
| Most Reserved Room Type | A |

---

## 🗂️ Dashboard Pages

### 1. Main
High-level KPIs including revenue, guest composition, and reservation status (Check-Out / Canceled / No-Show). Features a **Reservation by Month** trend line comparing current vs. previous year.

### 2. Travel
Covers the booking journey and channel mix:
- **Avg Lead Time** — how far in advance guests book
- **Reservation by Market Segment** — Online TA, Offline TA/TO, Direct, Groups, etc.
- **Top 10 Companies & Top 10 Agents** driving bookings
- **Distribution Channel breakdown** — TA/TO, Direct, Corporate, GDS
- **Deposit Type split** — No Deposit, Non-Refund, Refundable
- **Reservation by Country** — global map view of guest origins

### 3. Customer
Deep-dive into guest behavior by customer type (Transient, Contract, Transient-Party, Group):
- **Special Requests** frequency per customer type
- **ADR (Average Daily Rate)** by customer type
- **Meal plan** preferences
- **Cancellation behavior** — who cancels most

### 4. Room Type Analysis
Analyzes room switching behavior and reservation volume:
- Change rate per room type
- Total reservations per room
- Room transition matrix (from type → to type)

---

## 🔍 Filters & Slicers

| Filter | Options |
|---|---|
| Year | 2018 / 2019 / 2020 |
| Hotel Type | City Hotel / Resort Hotel |
| Weekend | True / False |

---

## 🛠️ Tools & Techniques

| Layer | Tool / Technique |
|---|---|
| Data Modeling | Power BI — Star Schema |
| Data Transformation | Power Query |
| Calculations | DAX Measures (YOY, ADR, Rates) |
| Visualization | Power BI Desktop |
| Map Visual | Microsoft Azure Maps |

---

## 💡 Key Insights

- **35.24% cancellation rate** is a major revenue risk — Transient customers are the primary driver
- **Room A** dominates reservations but also has the highest room change volume
- **Online TA** is the top market segment, followed by Offline TA/TO
- **No Deposit** policy accounts for the majority of bookings — and likely most cancellations
- Only **3.05% of guests** are repeat visitors, pointing to a guest retention opportunity
- Peak bookings hit in **October–November**, with a sharp drop in December

---

## 📁 Repository Structure

```
📦 luxury-hotel-dashboard
 ┣ 📊 Luxury_Hotel.pbix        # Main Power BI file
 ┣ 📁 Data/                    # Raw data files (CSV/Excel)
 ┗ 📖 README.md
```

---

*Power BI Dashboard Project — Hotel Analytics*
