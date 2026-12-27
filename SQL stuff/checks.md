Running initial checks for row counts: <br><br>
In pandas, read the csv files directly in DataFrames (df) and use df.info() to get no. of entries. <br>
Compare it with "select count(*)..." query of SQL to check if all the rows are imported. <br>

Check column name consistencies and their data type consistencies across tables for avoiding issues in future. <br>
Ran the following query to get a high-level check of whether salesDollars is product of quantity and price: <br>
select salesDollars, (salesPrice*salesQuantity) from sales limit 10 <br> 
This doesn't check the whole table though so a better way found is as follows: <br><br>
SELECT COUNT( * ) AS total_rows, <br>
       SUM(ABS(salesQuantity * salesPrice - salesDollars) > 0.01) AS mismatches <br>
FROM sales; <br><br>

Similar query can be used for purchases table "dollars" verification with "purchasePrice*quantity". <br> <br>
Now, we have to verify the dollars field in invoicePurchases (ip) field. Each invoice is linked to multiple product lines in the Purchases table. <br>
For ip table, verify if each poNumber or (vendorNumber, poNumber) is unique: <br>
SELECT vendorNumber, poNumber, COUNT( *) AS n <br>
FROM invoicepurchases <br>
GROUP BY vendorNumber, poNumber <br>
HAVING COUNT( *) > 1 <br>
LIMIT 10; <br><br>

Now, for a basic sample check, we can refer any particular poNumber of ip table in purchase table and check the sum of quantity and dollars against ip table values. <br>
SELECT SUM(quantity), SUM(dollars) FROM purchases WHERE poNumber = 8134; <br>
SELECT quantity, dollars FROM invoicePurchases WHERE poNumber = 8134; <br><br>

For a wider table check, following CTE-based query can be used: <br>
WITH po_lines AS ( <br>
  SELECT vendorNumber, poNumber, <br>
         SUM(quantity) AS line_qty, <br>
         SUM(dollars)  AS line_dollars <br>
  FROM purchases <br>
  GROUP BY vendorNumber, poNumber <br>
) <br>
SELECT COUNT(*) AS matched_pos, <br>
       SUM(ABS(ip.dollars - l.line_dollars) > 0.01) AS dollar_mismatches, <br>
       SUM(ip.quantity <> l.line_qty) AS qty_mismatches <br>
FROM invoicepurchases ip <br>
JOIN po_lines l <br>
  ON l.vendorNumber = ip.vendorNumber <br>
 AND l.poNumber     = ip.poNumber;<br><br>

This query shows out that 4207 records are fair to both tables but further iterative attempts at checks led to the conclusion that the remaining 1336 records of the invoicePurchase table are conflicting, unresolved and not suitable for the cases when invoice table is used. <br>

