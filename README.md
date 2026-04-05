# nassau-logistics-optimization
A data-driven logistics optimization project analyzing factory-to-customer shipping routes for Nassau Candy Distributor. This project evaluates route efficiency, identifies delays and geographic bottlenecks, and compares shipping performance across regions and ship modes using EDA, KPI analysis, and an interactive Streamlit dashboard.


Nassau Logistics Route Optimization
📌 Overview

This project analyzes factory-to-customer shipping route efficiency for Nassau Candy Distributor. It transforms raw shipment data into actionable insights to improve logistics performance, reduce delivery delays, and optimize supply chain operations.

The project combines data analysis, KPI evaluation, and an interactive Streamlit dashboard to provide route-level intelligence.

🎯 Problem Statement

Nassau Candy Distributor lacks visibility into:

Efficient vs inefficient shipping routes
Regions with frequent delivery delays
Impact of shipping modes on delivery time
Geographic bottlenecks in logistics operations

Without these insights, logistics decisions remain reactive instead of data-driven.

🧠 Objectives
Analyze shipping efficiency across routes
Identify high-delay and high-performance routes
Detect geographic bottlenecks
Compare shipping performance by ship mode
Enable data-driven logistics optimization
📊 Dataset Description

The dataset contains order and shipment details, including:

Order & Shipping Dates
Customer Location (City, State, Region)
Product & Division Details
Sales, Cost, and Profit
Shipping Mode
⚙️ Methodology
1. Data Cleaning
Validated date formats
Removed invalid/negative lead times
Handled missing values
Standardized location fields
2. Feature Engineering
Calculated Shipping Lead Time (days)
Defined routes:
Factory → Customer State/Region
Grouped by shipping modes
3. Route Analysis

For each route:

Total shipments
Average lead time
Lead time variability
4. Efficiency Benchmarking
Ranked routes (fastest → slowest)
Identified:
Top 10 efficient routes
Bottom 10 inefficient routes
5. Bottleneck Detection
Regions with high delays
High-volume + poor performance areas
6. Ship Mode Analysis
Compared standard vs expedited shipping
Evaluated cost vs time trade-offs
📈 Key Performance Indicators (KPIs)
Shipping Lead Time = Ship Date − Order Date
Average Lead Time per route
Route Volume (number of shipments)
Delay Frequency (%)
Route Efficiency Score
🗺️ Streamlit Dashboard Features
📊 Route Efficiency Overview
Average lead time by route
Route performance leaderboard
🌍 Geographic Analysis
US heatmap of shipping efficiency
Bottleneck visualization
🚚 Ship Mode Comparison
Lead time comparison by shipping type
🔍 Route Drill-Down
State-level insights
Order-level shipment tracking
🎛️ User Controls
Date range filter
Region/State selector
Ship mode filter
Lead-time threshold slider
🏭 Factory Locations
Factory	Latitude	Longitude
Lot's O' Nuts	32.88	-111.76
Wicked Choccy's	32.07	-81.08
Sugar Shack	48.11	-96.18
Secret Factory	41.44	-90.56
The Other Factory	35.11	-89.97
🧰 Tech Stack
Python
Pandas & NumPy
Matplotlib / Seaborn
Streamlit
Geospatial Analysis
📌 Key Insights (Example – update after your analysis)
Certain routes consistently show high delays
Specific regions act as logistics bottlenecks
Expedited shipping reduces lead time but increases cost
High-volume routes need optimization focus
🚀 How to Run the Project
# Clone the repository
git clone https://github.com/your-username/nassau-logistics-optimization.git

# Navigate to project folder
cd nassau-logistics-optimization

# Install dependencies
pip install -r requirements.txt

# Run Streamlit app
streamlit run app.py
📁 Project Structure
├── data/
├── notebooks/
├── app.py
├── requirements.txt
├── README.md
📌 Conclusion

This project provides a data-driven framework for logistics optimization by identifying inefficient routes, geographic bottlenecks, and performance gaps. It enables better decision-making to improve delivery reliability and operational efficiency.

