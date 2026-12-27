# Inventory and Vendor performance analysis
With this project, the aim is to study a six-table dataset and derive several findings for assessing Inventory levels and analyzing vendor performance and provide suggestions if suitable.

The dataset used is a case study dataset and was taken from:
Kaggle (Intiially): https://www.kaggle.com/datasets/bhanupratapbiswas/inventory-analysis-case-study
and original source (For corrections. This source is preferable): https://www.pwc.com/us/en/careers/university-relations/data-and-analytics-case-studies-files.html



<h2> Data validation </h2>
Invoice and purchase tables reconcile on 4,207 of 5,543 POs (product orders). The other 1,336 conflict on vendor, dates and PO number; amount-based matching was tested but not supported by dates, so they're excluded from invoice-based analysis. <br>
