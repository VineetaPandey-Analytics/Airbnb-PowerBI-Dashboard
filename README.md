# Airbnb Global Performance Dashboard (Guided Project)

A 3-page interactive Power BI dashboard analyzing global Airbnb listings, growth trends, city market share, pricing, seasonality, review behavior, and host verification metrics.

> **Note**: Guided Power BI project built following a step-by-step walkthrough by Mansi G., focusing on analytical decisions around data modeling, DAX, Pareto analysis, seasonality, pricing, and trust insights.

---

## Key KPIs & Highlights
- **Scale:** **279,712** total listings, **182,024** hosts, **10** cities, **144** property types, and **5M** reviews
- **Growth & COVID-19 Impact:** New listings peaked in **2015** at **44,886** (led by *Entire place* listings), saw a minor recovery in 2018–2019, and dropped sharply in **2020** during COVID-19
- **City Concentration:** **Paris, New York, and Sydney** account for nearly half of total listings and ~48% of total reviews
- **Pricing Comparison:** Average prices across room types show **Hotel room ($800)** > **Entire place ($673)** > **Shared room ($580)** > **Private room ($462)**
- **Review Frequency:** **86.3%** of reviewers left 1 review and **98.8%** left 3 or fewer (with an outlier of 283 reviews noted for review/data inspection)
- **Seasonality:** **Paris** and **Rome** lead review share from **April to August** (peak summer travel), while **New York** rises in **November–December**
- **Host Trust:** **66.9%** have both a profile picture and verified identity, while **32.6%** have a profile picture with unverified identity

---

## Report Structure (3 Pages)
1. **Listings & Historical Trend:** KPI cards and multi-line/area trend (2008–2021) across *Total Listings, Entire place, Private Room, Hotel Room,* and *Shared Room* with key milestone callouts.
2. **Market Share, Pricing & Ratings:** City-level superhost vs. non-superhost bar chart with cumulative %, average price by room type, rating detail switcher (*Overall Rating* / *Detailed Rating*), and category scores (*Accuracy, Cleanliness, Communication, Location, Value*).
3. **Review Frequency, Seasonality & Trust:** Reviewer frequency distribution with cumulative %, monthly review seasonality across top cities, and a host verification & profile photo breakdown.

---

## Tools & Skills Practiced
- **Power BI Desktop:** Multi-page report layout, interactive views, custom visual styling, and narrative callouts
- **Power Query & Data Modeling:** Data cleaning, transformation, and relationship setup
- **DAX:** Aggregations, averages, percentages, and cumulative calculations

---

## Files in This Repository
- `Global Airbnb Performance.pdf` – Exported 3-page report of the Power BI dashboard
- `README.md` – Project documentation and key takeaways

## Dataset Source
- **Source:** Maven Analytics Data Playground — *Airbnb Listings & Reviews* (`https://mavenanalytics.io/data-playground/airbnb-listings-reviews`)
