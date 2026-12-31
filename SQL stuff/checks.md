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

This query shows out that 4207 records are fair to both tables but further iterative attempts at checks led to the conclusion that the remaining 1336 records of the invoicePurchase table are conflicting, unresolved and not suitable for the cases when invoice table is used. <br><br><br>

Further checks made are listed below: <br> <br>
1. Checking nulls in key sales columns: <br>
SELECT SUM(salesQuantity IS NULL), SUM(salesDollars IS NULL), <br>
       SUM(salesDate IS NULL), SUM(brand IS NULL), SUM(vendorNo IS NULL) <br>
FROM sales;<br><b>Result: </b>No NULLs in these columns <br><br>
2. Checking ranges and date coverage in sales:<br>
SELECT MIN(salesDate), MAX(salesDate), MIN(salesQuantity), MAX(salesQuantity), <br> 
       MIN(salesPrice), MAX(salesPrice) FROM sales; <br> <b>Result: </b> Sales span 2016-01-01 through 2016-12-31 <br><br>
3. Checking date ranges and illogical values in purchases:<br>
   SELECT MIN(poDate), MAX(poDate), SUM(quantity <= 0), SUM(dollars <= 0), <br>
       SUM(receivingDate < poDate), SUM(payDate < invoiceDate) <br>
FROM purchases; <br> <b>Result: </b>Dates span 2015-12-20 through 2016-12-23. 153 records with dollars = 0 (not <0) <br><br>
4. Checking if brand + size makes a unique combnation for product prices table: <br> 
   SELECT brand, size, COUNT( *) FROM productprices <br>
GROUP BY brand, size HAVING COUNT( *) > 1 LIMIT 10; <br> <b> Result: </b>No duplicates. All brand+size combinations are unique. <br><br>
5. Checking if there are any sales brand missing from the product table:<br>
SELECT COUNT(*) FROM (SELECT DISTINCT brand FROM sales) s <br>
LEFT JOIN (SELECT DISTINCT brand FROM productprices) p ON p.brand = s.brand <br>
WHERE p.brand IS NULL; <br> <b>Result: </b> No such brands <br><br>

Some inconsistencies were found in productprices table's 'size' column which caused a significant drop in join capabilities with sales based on brand and size. After normalising size formats in productprices (e.g. 3000mL → 3L), unmatched sales pairs fell from 38% to 0.08% of sales dollars contribution (35 pairs); the remainder are pack-notation or unit variants and are excluded from product-table joins. <br><br>
Some sales pairs with no matching purchase pairs were found where brands never purchased in the purchases window (from 2015-12-20) but do appear in the beginv table.<br>So, these were sold from opening stock. <br><br> 
<b>Note: </b>Some format inconsistencies still remain in size columns across tables, but checks showed that their contribution to total dollars is barely around 0.08%. So, they were not interfered with. <br><br>


<h2> Findings during analysis </h2>
<h4>Q1</h4>
<ul>
       <li>Three vendor numbers carried multiple name spellings (due to trailing space, a 2016 rename, a legal-form change). <br> 
              A trimming query was applied for the whole table to trim any names with trailing spaces. <br>
              To preserve data and history, vendor names in purchase table (except trailing space records) were not interfered with. Instead, a new table vendordim was created for lookup.<br>
              For this particular question, the analysis keys on vendorNumber, with the vendordim lookup table (newly created) giving the most frequently used name of the vendor.</li>
       <li>Another interesting finding (assumption-based, not proof-based) was that some companies (with different vendorNumber + vendorName pairs) of the top 20 vendors might have the same parent, based on their name's first word. (no more ways to expand the finding were tested). This doesn't affect vedorNumber based results (like Q1) but for supplier-level views, the two parent groups would be affected with DIAGEO group maintaining 1st spot with a slightly higher share and SAZERAC group climbing from rank 11 to rank 8. These groups were recorded in a new table vendorgroup. </li>
</ul>

