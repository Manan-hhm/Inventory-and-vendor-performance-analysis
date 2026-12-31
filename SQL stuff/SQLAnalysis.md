<h2> Question-1 </h2>
<h4> Some findings before Q1 analysis: </h4>
<ul>
       <li>Three vendor numbers carried multiple name spellings (due to trailing space, a 2016 rename, a legal-form change). <br> 
              A trimming query was applied for the whole table to trim any names with trailing spaces. <br>
              To preserve data and history, vendor names in purchase table (except trailing space records) were not interfered with. Instead, a new table vendordim was created for lookup.<br>
              For this particular question, the analysis keys on vendorNumber, with the vendordim lookup table (newly created) giving the most frequently used name of the vendor.</li>
       <li>Another interesting finding (assumption-based, not proof-based) was that some companies (with different vendorNumber + vendorName pairs) of the top 20 vendors might have the same parent, based on their name's first word. (no more ways to expand the finding were tested). This doesn't affect vedorNumber based results (like Q1) but for supplier-level views, the two parent groups would be affected with DIAGEO group maintaining 1st spot with a slightly higher share and SAZERAC group climbing from rank 11 to rank 8. These groups were recorded in a new table vendorgroup. </li>
</ul>
<h4> Analysis insights and query: </h4>
<i> 'DIAGEO NORTH AMERICA INC.' leads the spend chart with approx. $50.95M spend accounting for ~15.83% share of the total.<br> 17 of the 126 vendors account for more than 80% of total spends
</i><br>
<b>Query: </b> <br>
WITH vendor_spend AS ( <br>
  SELECT vendorNumber, <br>
         SUM(dollars) AS spend, <br>
         SUM(quantity) AS units <br>
  FROM purchases  <br>
  GROUP BY vendorNumber  <br>
)  <br>
SELECT s.vendorNumber, d.vendorName, s.spend, <br>
       ROUND(100 * s.spend / SUM(s.spend) OVER (), 2) AS pct_of_total, <br>
       ROUND(100 * SUM(s.spend) OVER (ORDER BY s.spend DESC) / SUM(s.spend) OVER (), 2) AS cumulative_pct, <br>
       RANK() OVER (ORDER BY s.spend DESC) AS spend_rank <br>
FROM vendor_spend s <br>
JOIN vendordim d ON d.vendorNumber = s.vendorNumber <br>
ORDER BY s.spend DESC <br>
LIMIT 20; <br>
