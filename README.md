📊 Oil & Energy Analysis Dashboard (Power BI)
🔍 Project Overview

This project presents an interactive Power BI dashboard analyzing global oil production and consumption trends. The goal is to understand energy demand patterns and identify the gap between production and consumption.

🏗️ Data Model:
A Star Schema data model was implemented:
Fact Table: Fact_Oil
Dimension Tables: Dim_Country, Dim_Date
This structure improves performance and enables efficient data analysis.

📐 DAX Measures
The following key DAX measures were created:

Total Production = SUM of oil production
Total Consumption = SUM of oil consumption
Net Oil = Production − Consumption
These measures help in analyzing trends and comparing energy metrics.

📈 Key Insights
Oil consumption is higher than production, indicating dependency on imports.
Consumption has steadily increased over time due to rising energy demand.
The gap between production and consumption is widening.

📖 Data Story
     Oil consumption has grown significantly over the years, while production remains relatively stable. This imbalance highlights increasing dependence on external energy sources and the need for sustainable alternatives.

🎨 Dashboard Design
      A dark theme was used to enhance visual appeal and provide a modern, engaging user experience instead of traditional light-themed dashboards.

📂 Files Included
Power BI Dashboard (.pbix)
Exported Report (.pdf)
Dashboard Preview (.png)

📊 Tools Used
Power BI
DAX
Data Modeling

🔗 Dataset Source
    Our World in Data (OWID) Energy Dataset
