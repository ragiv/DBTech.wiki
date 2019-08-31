## ETL Process
## SSIS Design patterns - Based on each version
## SSIS - Package deployment model vs Project Deployment model
## Load data from Excel - Load multiple Excel files 
1. Suppose Excel has multiple columns, for example Customer and his order details. Here the excel sheet has duplicate customers, from this just load those customers into a master table "Customer" and use that ID as reference for other data obviously of ORDER data.
2. Fetch only columns and store into a table: [Ref](https://www.mssqltips.com/sqlservertip/1674/retrieve-excel-schema-using-sql-integration-services-ssis/)

## Use of HASHBYTES: We can use to find the updated/new rows from the target when compare to source/stage.
We have to add a new Column to the Stage table and update hash value 
Example:


### What is SSIS Framework?
### What is SSIS Design patterns?
