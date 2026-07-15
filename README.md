🚚 Operations & Delivery Dashboard | Power BI

## 📌 Project Overview

The **Operations & Delivery Dashboard** is an interactive Power BI project designed to monitor delivery performance and service quality. The dashboard helps businesses analyze delivery efficiency, customer satisfaction, and operational performance through key performance indicators (KPIs) and interactive visualizations.

This project demonstrates skills in **Power BI**, **DAX**, **Data Modeling**, **Data Visualization**, and **Business Intelligence**.

---

## 🎯 Objectives

- Monitor delivery performance.
- Measure customer satisfaction through ratings.
- Track on-time delivery percentage.
- Analyze orders by delivery status.
- Compare order distribution across different areas.
- Support operational decision-making with interactive reports.

---

## 🛠 Tools & Technologies

- Microsoft Power BI
- Microsoft Excel
- DAX (Data Analysis Expressions)
- Power Query
- Data Modeling

---

## 📊 Key Performance Indicators (KPIs)

- Average Delivery Time
- Average Customer Rating
- On-Time Delivery Percentage
- Total Orders
- Orders by Delivery Status
- Orders by Area

---

## 📈 Dashboard Visuals

### KPI Cards
- Average Delivery Time
- Average Rating
- On-Time Delivery %

### Charts
- Bar Chart – Orders by Area
- Column Chart – Orders by Delivery Status
- Line Chart – Average Delivery Time by Month

### Interactive Features
- Year Slicer
- Area Slicer
- Delivery Status Slicer
- Cross Filtering
- Drill Down

---

## 📐 DAX Measures

### Total Orders

```DAX
Total Orders = COUNT('Sheet1'[Order ID])
```

### Average Delivery Time

```DAX
Avg Delivery Time = AVERAGE('Sheet1'[DeliveryTime Min])
```

### Average Rating

```DAX
Avg Rating = AVERAGE('Sheet1'[Rating])
```

### On-Time Orders

```DAX
On Time Orders =
CALCULATE(
    [Total Orders],
    'Sheet1'[DeliveryTime Min] <= 45
)
```

### On-Time Delivery %

```DAX
On Time % =
DIVIDE([On Time Orders], [Total Orders])
```

---

## 📋 Project Workflow

1. Import Excel dataset into Power BI.
2. Clean and transform data using Power Query.
3. Create relationships and data model.
4. Develop DAX measures for KPIs.
5. Build interactive dashboard visuals.
6. Add slicers and formatting.
7. Validate results and publish the dashboard.

---

## 💡 Business Insights

- Identify areas with the highest order volume.
- Measure delivery efficiency using average delivery time.
- Monitor customer satisfaction through ratings.
- Evaluate operational performance using delivery status.
- Track on-time delivery percentage for service improvement.

---

## 📷 Dashboard Preview

> Add your dashboard screenshot here.

Example:

```
images/Operations_Dashboard.png
```

---

## 📁 Project Structure

```
Operations-Delivery-Dashboard/
│
├── Dataset/
│   └── Operations_Dataset.xlsx
│
├── Dashboard/
│   └── Operations_Delivery_Dashboard.pbix
│
├── Images/
│   └── Dashboard.png
│
└── README.md
```

---

## 🚀 Skills Demonstrated

- Power BI Dashboard Development
- Data Cleaning using Power Query
- DAX Calculations
- Data Modeling
- KPI Design
- Interactive Dashboard Development
- Business Intelligence
- Data Visualization

---

## 📚 Learning Outcomes

Through this project, I gained hands-on experience in:

- Building business dashboards in Power BI
- Writing DAX measures
- Creating interactive reports
- Designing KPI-driven dashboards
- Transforming raw data into actionable insights

---

## 👨‍💻 Author

**Rogith Kumar**

- Power BI Developer
- Data Analyst
- Business Intelligence Enthusiast

---

⭐ If you found this project useful, feel free to star this repository!
