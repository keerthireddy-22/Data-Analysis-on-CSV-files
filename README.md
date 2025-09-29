# Data-Analysis-on-CSV-files
Basic data insights using python.

The notebook begins by importing the necessary libraries, Pandas for data handling and Matplotlib for visualization. The dataset sales_data.csv, which contains sample sales information including product type, region, sales amount, quantity, and dates, is then loaded into a DataFrame. A quick preview, along with dataset information and summary statistics, helps in understanding the structure and type of data available.

Next, the analysis starts with total sales by product. Using the groupby() function, sales values are aggregated by product, and the results are displayed in both tabular and bar chart form. This makes it easy to compare how each product contributes to overall sales. Similarly, total sales by region are calculated and visualized, highlighting geographical differences in performance.

The code also examines monthly sales trends by converting the date column into a proper datetime format, extracting the month, and then grouping the sales data by month. The results are plotted as a line chart to clearly show how sales fluctuate over time.

Finally, the notebook includes a pivot table analysis to see how each product performs across different regions. This multi-dimensional view is visualized using a stacked bar chart, which allows direct comparison of sales distribution among regions for every product.

In summary, the notebook provides a complete mini-sales analysis workflow: loading data, exploring it, summarizing with groupby and pivot tables, and creating meaningful visualizations. This structured approach makes it easy to extract insights about product performance, regional sales differences, and overall sales trends over time.
