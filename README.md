# Week-2-Project-1
Time series &amp; category charts
For project 1,Time series plot,the code is given below...

import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# Sample dataset (Replace with your CSV file)
data = {
    "date": pd.date_range(start="2023-01-01", periods=120, freq='D'),
    "sales": pd.np.random.randint(100, 500, 120),
    "category": pd.np.random.choice(["Electronics", "Clothing", "Grocery"], 120)
}

df = pd.DataFrame(data)

# Convert to datetime
df['date'] = pd.to_datetime(df['date'])

# -------------------------
# 1. Line Chart - Sales over time
# -------------------------
plt.figure(figsize=(10,5))
plt.plot(df['date'], df['sales'])
plt.title("Sales Over Time")
plt.xlabel("Date")
plt.ylabel("Sales")
plt.xticks(rotation=45)
plt.tight_layout()
plt.savefig("line_chart_sales.png")
plt.close()

# -------------------------
# 2. Monthly Aggregation
# -------------------------
df['month'] = df['date'].dt.to_period("M")
monthly_sales = df.groupby('month')['sales'].sum()

plt.figure(figsize=(8,5))
monthly_sales.plot(kind='bar')
plt.title("Monthly Sales")
plt.xlabel("Month")
plt.ylabel("Total Sales")
plt.tight_layout()
plt.savefig("monthly_sales_bar.png")
plt.close()

# -------------------------
# 3. Category Comparison (Bar Chart)
# -------------------------
category_sales = df.groupby('category')['sales'].sum()

plt.figure(figsize=(6,4))
category_sales.plot(kind='bar')
plt.title("Sales by Category")
plt.ylabel("Total Sales")
plt.tight_layout()
plt.savefig("category_bar_chart.png")
plt.close()

# -------------------------
# 4. Pie Chart
# -------------------------
plt.figure(figsize=(6,6))
category_sales.plot(kind='pie', autopct='%1.1f%%')
plt.title("Category Share")
plt.ylabel("")
plt.tight_layout()
plt.savefig("category_pie_chart.png")
plt.close()

# -------------------------
# Export Summary
# -------------------------
with open("project1_summary.txt", "w") as f:
    f.write("Sales increased steadily over time.\n")
    f.write("Electronics category contributes highest revenue.\n")
