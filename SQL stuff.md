<h1>Importing .CSV file to MySQL Workbench</h1>
SQL data import wizard falls short for importing huge .CSV files as it processes row by row. <br>

Thus, in case of large .CSV files, we need to first create a table with suitable columns and data types and then execute 
a query of the following format to import data:

LOAD DATA LOCAL INFILE "file_path" <br>
INTO TABLE database.table <br>
FIELDS TERMINATED BY ',' <br>
ENCLOSED BY '"' <br>
LINES TERMINATED BY '\n' <br>
IGNORE 1 ROWS; <br>
(IGNORE ROWS to be used only in case .CSV file has a header row) 
<br>
<br>
<br>
