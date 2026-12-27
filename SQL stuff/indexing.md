For huge table search space and/or iteratively searching queries, indexing helps improve performance and avoid timeouts. <br>
For the bigger tables of this dataset (especially the sales table with 12.8M+ records), indexing is really helpful. <br>
Indexes can be created on columns to be frequently used for JOIN, WHERE, GROUP BY and other similar use cases. <br><br>
Following are the indexes used for inventory dataset of this repo: <br><br>
Purchases: <BR>
ALTER TABLE purchases <BR>
  ADD INDEX idx_purch_vendor_po (vendorNumber, poNumber), <BR>
  ADD INDEX idx_purch_brand (brand); <BR><BR>

Product prices: <BR>
ALTER TABLE productprices ADD INDEX idx_pp_brand (brand); <BR><BR>

Invoice purchases: <BR>
ALTER TABLE invoicepurchases ADD INDEX idx_ip_vendor_po (vendorNumber, poNumber); <BR><BR>

Sales (Most important): <BR>
ALTER TABLE sales <BR>
  ADD INDEX idx_sales_brand_vendor (brand, vendorNumber), <BR>
  ADD INDEX idx_sales_date (salesDate), <BR>
  ADD INDEX idx_sales_store_brand (store, brand); <BR> <BR>

<h3>Index benefit example with salesDate based query on sales table:</h3>
<h5>Before indexing: </h5>
<img width="1362" height="445" alt="Screenshot 2026-12-28 004732" src="https://github.com/user-attachments/assets/618355f8-4cd1-40d0-a722-9a480096cac0" /> <br>
<h6>After indexing: </h6>
<img width="1362" height="442" alt="Screenshot 2026-12-28 004914" src="https://github.com/user-attachments/assets/e302467d-ff6a-4b73-a935-ba879e16ec69" />

<i> The 'filtered' field indicates that 100% of the effort was useful unlike 19% (and rest wasted) without index <br>
    Searching effort reduced from 12,742,144 to 187,630 rows (~68 times or 98.5% reduction) <br>
</i>
