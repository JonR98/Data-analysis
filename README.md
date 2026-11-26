# Financial Performance Dashboard

An interactive **Power BI financial analysis dashboard** built to demonstrate data transformation, DAX development, and business-oriented data visualisation.

## Project Overview

This project uses financial data to analyse sales and profitability across different **countries, products, and business segments**.

The goal was to transform raw financial data into an interactive dashboard that allows users to quickly identify sales performance, profitability, and trends.

### Key questions explored

- Which countries generate the highest sales?
- Which products contribute the most to revenue?
- Which business segments generate the most profit?
- How does sales performance change over time?
- What is the overall profit margin?

## Dashboard

![Financial Performance Dashboard](financial-dashboard.png)

The dashboard includes:

- **Total Sales**
- **Total Profit**
- **Total Units Sold**
- **Profit Margin**
- Sales trend over time
- Sales by country
- Sales by product
- Profit by business segment
- Interactive country filtering

## Tools & Technologies

| Tool | Purpose |
|---|---|
| **Power BI Desktop** | Data visualisation and dashboard development |
| **Power Query** | Data transformation and preparation |
| **DAX** | Analytical measures and KPI calculations |
| **GitHub** | Version control and project documentation |

## Data Preparation

I used **Power Query** to prepare the financial dataset before building the dashboard.

The preparation process included:

- Reviewing the available data fields
- Checking and transforming data types
- Preparing numerical fields for analysis
- Creating and validating calculated columns where required
- Loading the transformed dataset into the Power BI data model

## DAX Measures

I created DAX measures to calculate the main KPIs used in the dashboard.

### Total Sales

```DAX
Total Sales =
SUM('financials'[Sales])
```

### Total Profit

```DAX
Total Profit =
SUM('financials'[Profit])
```

### Total Units Sold

```DAX
Total Units Sold =
SUM('financials'[Units Sold])
```

### Profit Margin

Rather than summing individual row-level profit margins, the dashboard calculates the overall margin from total profit and total sales:

```DAX
Profit Margin % =
DIVIDE(
    [Total Profit],
    [Total Sales]
)
```

### Average Sales per Unit

```DAX
Average Sales per Unit =
DIVIDE(
    [Total Sales],
    [Total Units Sold]
)
```

## Dashboard Design

The dashboard was designed around four main analytical areas.

### 1. Financial KPIs

The top section provides a quick overview of:

- Total Sales
- Total Profit
- Total Units Sold
- Profit Margin

### 2. Sales Analysis

Sales are analysed across:

- Time
- Countries
- Products

This allows users to compare revenue performance from different perspectives.

### 3. Profitability Analysis

Profit is analysed by business segment to identify which segments contribute most to overall profitability.

### 4. Interactive Filtering

A **Country slicer** allows users to filter the dashboard and dynamically update the KPIs and visualisations.

## Key Results

The dashboard provides an overview of the financial performance of the dataset.

Current dashboard results include:

- **Total Sales:** 118.73 million
- **Total Profit:** 16.89 million
- **Total Units Sold:** 1.13 million
- **Profit Margin:** 14.23%

### Key Insights

The dashboard can be used to identify patterns such as:

- Which countries are the strongest contributors to sales
- Which products generate the highest revenue
- Which business segments contribute most to profit
- How sales develop over time

> **Note:** The specific business insights should be interpreted from the interactive dashboard and may change depending on the selected filters.

## What I Learned

This project gave me practical experience with the end-to-end Power BI workflow:

**Raw data → Power Query → Data model → DAX → Visualisation → Business insights**

In particular, I practised:

- Transforming and preparing data with Power Query
- Creating reusable DAX measures
- Working with filter context in Power BI
- Building KPI cards and interactive visualisations
- Using slicers to make reports interactive
- Presenting financial information in a clear business-oriented format

## Future Improvements

Possible next steps for the project include:

- Adding more detailed month-over-month analysis
- Creating year-over-year growth measures
- Adding additional profitability KPIs
- Improving the visual design and layout
- Adding more interactive filters
- Expanding the dashboard with additional business questions

## Project Structure

```text
financial-dashboard/
│
├── financial-dashboard.pbix
├── dashboard-screenshot.png
└── README.md
```

## Project Purpose

This project was created as a **portfolio project to demonstrate practical skills in Power BI, data transformation, DAX, and data visualisation**.

The focus was not only on creating charts, but on turning financial data into an interactive report that can support business-oriented analysis.