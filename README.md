# ✈️ Uzbekistan Aviation Analytics Dashboard | Power BI

An interactive Power BI dashboard analyzing the performance of Uzbekistan's airline industry: flights, passengers, fuel efficiency, CO2 emissions, customer ratings, and financial results across five airlines.

> 📌 **Note:** This is a learning project. All data is sample (fictional) data created for practice and does not represent real airline figures.

![Dashboard Preview](images/dashboard.png)

---

## 📊 Dashboard Pages

### 1. Dashboard (Overview)
- **KPI cards:** total flights, passengers, fuel consumption (L/km), CO2 per passenger, seats, average flight time
- **Flights by airline:** donut chart
- **Customer ratings by airline:** bar chart
- **Revenue, operating costs, and estimated profit by airline:** clustered column chart
- **Monthly passenger trend:** line chart

### 2. Route & City Analysis
- Departure airports and destination cities with flight counts
- Same KPI cards, filtered by the selected airline and period

![Route & City Analysis](images/route_city.png)

---

## 🎛 Interactivity

The dashboard is fully interactive. Every visual responds to these slicers:
- **Month:** Jan – Dec
- **Year:** 2023, 2024, 2025
- **Airline:** Uzbekistan Airways, Centrum Air, Humo Air, Qanot Sharq, Silk Avia

---

## 🛠 Tools & Skills

| Tool | Used for |
|------|----------|
| **Power BI** | Data modeling, visualization, dashboard design |
| **DAX** | KPI measures and calculations |
| **Power Query** | Data cleaning and transformation |
| **PostgreSQL** | SQL analysis of the same dataset |

**Skills practiced:** writing DAX measures, building a data model, working with slicers, dashboard layout and design. The interface and measure names are in Uzbek.

---

## 📁 Repository Structure

```
├── data/              # Sample dataset
├── sql/               # PostgreSQL analysis queries
├── images/            # Dashboard screenshots
├── uzbek_airlines.pbix
└── README.md
```

---

## 🚀 How to Use

1. Clone the repository:
   ```bash
   git clone https://github.com/hamroali/<repo-name>.git
   ```
2. Open `uzbek_airlines.pbix` in **Power BI Desktop**.
3. Use the month, year, and airline slicers to explore the data.

---

## 🙏 Acknowledgment

The dashboard design was inspired by an Indian Airlines Power BI tutorial on YouTube. I rebuilt it with my own Uzbek-language dataset and measures.

---

## 📬 Contact

**Hamroali Safarov** | Data Analyst / Junior Data Engineer

- GitHub: [hamroali](https://github.com/hamroali)
- Telegram channel: [t.me/aliy_datadeveloper](https://t.me/aliy_datadeveloper)

⭐ If you found this project useful, please give it a star!
