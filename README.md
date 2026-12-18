# Introduction
In Retail sales analysis, we have analysed a dataset consisting various data points about a retail store. The Analysis is performed using 4 popular libraries for Data Analysis that are - Pandas, Numpy, Matplotlib and Seaborn. 
# Business Problem
In this, we analyse the data of the retail store to identify the areas, products, regions or factors negatively affecting the profits of the retail store and suggest recommendations to improve it. 
# Dataset Description and Source
The Dataset contains the following Columns - Order ID, Order Date, Sales, Profit, State, City, Customer ID, Customer Name, Category, Sub Category, Product Name and Product ID. Each column is crucial for the analysis.
The Source of this dataset is - www.kaggle.com
# Tools and Technologies
The following tools and technologies have been used for prelimanary analysis, data cleaning, EDA and visualization.
* Pandas
* Numpy
* Matplotlib
* Seaborn
* VS Code
# Data cleaning Processes
* Identifying if null values exist using .isnull() function of pandas across all columns.
* If null values exist, we either delete the rows or fill those values some other way like by taking a mean of values from adjacent rows. 
* Identifying if duplicate values exist using .duplicated() and remove them.
* Using fillna(), dropna() for more operations.
# Key Findings
The key findings generated from my analysis is :
* Sales are high but profit margin is low for the retail store.
* Metro cities have more profit margin than small cities.
* Central region of US have lowest profit margin and the stores in some of its major cities are in losses as well.
* Technology is the most profitable category of products, while Furniture is the least Sub Category
* Tables is the least profitable sub category of product, while copiers is the most profitable.
* The total profit margin for the retail store is just 12%
* New York City has the maximum orders (915).
# Visualisations
Various graphs such as bar, line, multiple bar graphs have been used to present the insights found in a visually appealing way. 
# Business Recommendations 
* 1.Discounts should be implemeneted while keeping cost prices in mind so that they should not cause losses to Superstore.
* 2. Superstore should also investigate the overall low profit margin in regions when compared to individual large cities. 
Like New york city has 24% Profit margin but East region has only 13%. This may probably hint towards decline in smaller cities and
is worth investigating.
* 3.Superstore should investigate why central region has lower profit margins overall as well as major cities in Central region like
Dallas, Chicago and San Antonio are going into losses.
* 4. Furnitures like Tables are going into losses and require action regarding their prices and discounts. 



