Running initial checks for row counts: <br><br>
In pandas, read the csv files directly in DataFrames (df) and use df.info() to get no. of entries. <br>
Compare it with "select count(*)..." query of SQL to check if all the rows are imported. <br>

Check column name consistencies and their data type consistencies across tables for avoiding issues in future. <br>
Ran the following query to get a high-level check of whether salesDollars is product of quantity and price: <br>
select salesDollars, (salesPrice*salesQuantity) from sales limit 10 <br> 
This doesn't check the whole table though so a better way found is as follows: <br>
SELECT COUNT(*) AS total_rows,
       SUM(ABS(salesQuantity * salesPrice - salesDollars) > 0.01) AS mismatches
FROM sales;

