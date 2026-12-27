# 🍔 Restaurant Delivery Channel Profitability & Margin Optimization

## 📌 Project Overview
An end-to-end **Power BI Business Intelligence** project analyzing monthly revenue, order volume, operating costs, and net profitability across **1,600+ restaurant outlets** in Auckland (CBD, North Shore, South Auckland, and West Auckland). The dashboard evaluates performance across four order channels—**In-Store, UberEats, DoorDash, and Self-Delivery**—to help restaurant operators optimize delivery margins.

---

## 🎯 Business Problem
While third-party food delivery apps (UberEats and DoorDash) drive high order volumes, high commission rates (**27%–33%**) combined with food costs (COGS) and operating expenses (OPEX) severely erode profit margins. This project identifies which restaurant segments and cuisines are losing money on aggregators and quantifies the financial benefit of shifting toward self-delivery.

---

## 📊 Key Performance Indicators (KPIs)
* **Total Revenue:** $36.73M
* **Total Net Profit:** $7.87M
* **Overall Profit Margin:** 21.42%
* **3rd-Party Aggregator Profit (UberEats + DoorDash):** $409.61K
* **Loss-Making Stores:** 408 outlets

---

## 🛠️ Tools & Technical Implementation
* **Microsoft Power BI Desktop:** Data modeling, DAX measures, interactive slicers, and multi-page report design.
* **Power Query & Excel:** Data cleaning, data type standardization, and calculated financial metrics.
* **Core DAX Measures Created:** `Total Revenue`, `Total Net Profit`, `Profit Margin %`, `3rd Party Profit`, and `Loss Making Stores`.

---

## 📈 Dashboard Structure
1. **Page 1 — Executive Overview:** High-level KPI cards, segment-wise Revenue vs. Net Profit comparison (`QSR`, `Cafe`, `Full-service`, `Ghost Kitchen`), and channel-level net profit breakdown.
2. **Page 2 — Commission Impact & Cuisine Profitability:** Interactive `Segment` and `Subregion` slicers, `Commission Rate vs. 3rd Party Profit` scatter analysis, and profitability ranking across cuisines (`Pizza`, `Burgers`, `Indian`, `Chinese`, `Thai`, `Chicken Dishes`, `Kebabs/Mediterranean`).

---

## 💡 Key Business Insights & Recommendations
* **Full-Service Margin Crisis:** Full-service restaurants suffer heavy net losses on UberEats and DoorDash due to high COGS (~35%–40%) and OPEX (~45%–55%) compounded by 27%–33% platform commissions.
* **Ghost Kitchen Efficiency:** Ghost kitchens maintain the lowest OPEX (~20%–34%), making them consistently profitable even on high-commission third-party platforms.
* **Self-Delivery Advantage:** High-volume categories like **Pizza** and **Burgers** generate substantially higher net profits through **Self-Delivery**, where flat per-order delivery costs ($0.89–$5.31) are far lower than percentage-based aggregator commissions.
* **Actionable Strategy:** Full-service outlets should limit third-party delivery menus to high-margin bundles or transition local orders within a 10–12 km radius to in-house self-delivery.
