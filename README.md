# Inventory and Vendor performance analysis
With this project, the aim is to study a six-table dataset and derive several findings for assessing Inventory levels and analyzing vendor performance and provide suggestions if suitable.

The dataset used is a case study dataset and was taken from:
Kaggle (Intiially): https://www.kaggle.com/datasets/bhanupratapbiswas/inventory-analysis-case-study
and original source (For corrections. This source is preferable): https://www.pwc.com/us/en/careers/university-relations/data-and-analytics-case-studies-files.html
<br><br>
<h2> Dataset contents </h2>

Dataset contains six tables as described below:<br>
<ol>
  <li>beginv: Inventory snapshot at the start of the year</li>
  <li>endinv: Inventory snapshot at the end of the year</li>
  <li>invoice purchases: Invoices with dates and total product quantities and prices per purchase order</li>
  <li>purchases: Quantity and prices per product of an order</li>
  <li>product prices: Purchasing prices for individual products.</li>
  <li>sales: All the sales of products with their sale price.</li>
</ol>
<br>

<h2> Data validation </h2>
<ul>
<li>All six tables verified against source CSVs (row counts, column sums, text lengths, date ranges)<br>
salesQuantity × salesPrice = salesDollars on every row; sales cover 2016-01-01 to 2016-12-31.</li><br>
<li>Beginning and ending inventory snapshots bracket the sales year.</li> <br>
<li>Invoice and purchase tables reconcile on 4,207 of 5,543 POs (purchase orders). The other 1,336 share a PO number but differ in vendor, dates and amounts; amount-based matching was tested but not supported by dates, so they're excluded from invoice-based analysis.</li> <br>
<li> Key findings for table productprices: 4 products have unknown volume (stored as NULL); 1 record has a blank description (also stored as NULL); one product has volume 162.5. (The only volume with a digit > 0 on the right of decimal point.) Column converted from text to decimal(10,2) for feasibility. </li> <br>
<li>Purchase table: Purchase period spans 2015-12-20 through 2016-12-23. The table has 153 (~0.0064%) rows with purchasePrice & dollars = 0 but non-zero quantity. These are assumed as free goods/samples; included in quantity-based metrics but excluded from average cost metrics.</li> <br>
<li>Vendor labels across purchases join productprices: purchases agrees with the product master on 99.75% of lines (1,381,229 of 1,384,667).</li> <br>

These are the key notes of validation phase. More details can be found in <a href = "https://github.com/Manan-hhm/Inventory-and-vendor-performance-analysis/blob/b7f0a27e529dc13935b489ee08b553c236026274/SQL%20stuff/checks.md"> checks.md </a>

</ul>

<h2>Analysis insights</h2>
This section includes findings made from the dataset using SQL for solving various defined questions:
<ol>
  <li><b>Question:</b> Which vendors account for the most purchase spend, and what share of the total? <br>
      <b>Insight: </b> 17 of 126 vendors account for more than 80% of $321.9M in 2016 purchase spend, with 'Diageo North America Inc.' alone representing 15.83%. <br>
 Pareto chart (made using MS Excel) link for this query : <a href="https://github.com/Manan-hhm/Inventory-and-vendor-performance-analysis/blob/main/images/paretoVendorSpend.png" > Pareto_Vendor_Spend </a> </li>
  <li>Monthly sales trend, month-over-month change, seasonality</li>
</ol>
