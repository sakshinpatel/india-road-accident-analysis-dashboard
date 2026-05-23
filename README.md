# 🚦 India Road Accident Analysis Dashboard

![Dashboard Preview](india_road_accident_dashboard.png)

> A comprehensive data analytics project examining road accident patterns across India — built to uncover actionable insights that can inform policy, awareness campaigns, and safety interventions.

---

## 📌 Project Overview

Road accidents remain one of India's most critical public safety challenges. This project dives deep into a large-scale dataset of road accidents across Indian states to identify patterns in **accident frequency**, **severity**, **seasonal trends**, and **contributing causes** — all visualized through an interactive Power BI dashboard.

Whether you're a policymaker, researcher, or data enthusiast, this project translates raw accident data into clear, decision-ready insights.

---

## 🎯 Objectives

- Identify **high-risk states and regions** with the most accident-prone roads
- Analyze **monthly and seasonal trends** in accident frequency
- Understand the **distribution of accident severity** (minor, major, fatal)
- Pinpoint the **leading causes** of road accidents in India
- Provide a clean, interactive dashboard for non-technical stakeholders

---

## 📊 Dashboard Highlights

| Metric | Value |
|---|---|
| 🚗 Total Accidents | 20,000+ |
| ☠️ Fatal Cases | ~2,987 |
| 🩸 Total Casualties | 35,000+ |
| 📅 Data Span | Full Calendar Year |
| 🗺️ States Covered | 7+ Major States |

### Key Visuals in the Dashboard

- **KPI Cards** — At-a-glance totals for accidents, fatalities, and casualties
- **Monthly Accident Trend** — Line chart showing peak accident months (Jan–Feb spike)
- **Accident Severity Distribution** — Donut chart breaking down minor (55%), major (30%), and fatal (15%) cases
- **Major Causes Treemap** — Visual weight of distraction, overspeeding, weather, drunk driving, and poor roads
- **Top Accident-Prone States** — Horizontal bar chart with Maharashtra leading at 5K+ accidents
- **State Filter** — Interactive slicer for state-level drill-down

---

## 🗂️ Project Structure

```
📁 India-Road-Accident-Analysis/
│
├── 📁 Dataset/
│   └── indian_roads_dataset.xlsx     # Raw dataset (~2,625 KB)
│
├── 📊 Accident_Analysis.pbix         # Power BI Dashboard file
│
└── 📄 README.md                      # Project documentation
```

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| **Microsoft Power BI** | Dashboard creation & interactive visualizations |
| **Microsoft Excel** | Dataset storage and preliminary exploration |
| **DAX (Data Analysis Expressions)** | Custom measures and calculated columns |
| **Power Query** | Data cleaning and transformation |

---

## 📈 Key Insights

1. **Maharashtra** is the most accident-prone state with over **5,000 recorded accidents**, followed by Punjab, Tamil Nadu, and West Bengal (each ~2,600).

2. **January and February** see the highest accident counts (~2,044 and ~2,043 respectively), suggesting cold weather and festive travel as contributing factors.

3. **Major accidents dominate** at 55.13% of all cases, while fatal accidents account for ~15% — indicating significant room for injury-reduction interventions.

4. **Driver distraction** and **overspeeding** are the two largest causes of accidents, making them prime targets for awareness campaigns.

5. Accident numbers show a **consistent decline from March through August**, before a slight uptick in the holiday season (October–December).

---

## 🚀 How to Use

1. **Clone the repository**
   ```bash
   git clone https://github.com/sakshi-patel/india-road-accident-analysis.git
   ```

2. **Open the dataset** in Microsoft Excel (located in `/Dataset/`)

3. **Open the dashboard** — Launch `Accident_Analysis.pbix` in Power BI Desktop

4. **Interact with the dashboard** — Use the State filter on the top right to drill down by state

> ⚠️ Requires **Power BI Desktop** (free) to view the `.pbix` file. Download it [here](https://powerbi.microsoft.com/desktop/).

---

## 📋 Dataset Information

| Attribute | Details |
|---|---|
| **File Name** | `indian_roads_dataset.xlsx` |
| **File Size** | ~2,625 KB |
| **Key Columns** | `accident_id`, `state`, `accident_severity`, `casualties`, `cause`, `month` |
| **Source** | Indian road accident records |

---

## 💡 Future Scope

- [ ] Integrate **time-of-day analysis** (morning rush vs. night driving)
- [ ] Add **road type breakdown** (highway vs. urban vs. rural)
- [ ] Include **weather condition correlation** with accident severity
- [ ] Expand to **multi-year trend analysis** for longitudinal insights
- [ ] Build a **predictive model** for accident-prone zones using Python/ML

---

## 👤 About the Author

**Sakshi Patel**
📧 sakshinpatel2005@gmail.com
🔗 [LinkedIn](https://linkedin.com/in/sakshi-patel) | [GitHub](https://github.com/sakshi-patel)

*Aspiring Data Analyst passionate about using data to solve real-world problems and drive meaningful change.*

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

<div align="center">

⭐ **If you found this project useful, please consider giving it a star!** ⭐

*Made with ❤️ and data*

</div>
