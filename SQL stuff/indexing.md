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
