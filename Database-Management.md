# Database Driver
Upload the MySQL driver file (eg. mysql-connector-java-8.0.27.jar) to {PAYARA-HOME}/glassfish/lib directory. Restart the Payara server.
# Database Creation
## Import JMTS databases with Webmin
Create jmts, jmts3 and jmts5 databases using the MariaDB Database Server module. Select each database and import a backup database by selecting "Execute SQL" -> "Run SQL from file" -> "From uploaded file". Any displayed errors after importation may be ignored.  

NB: Capitalize the table named sequence to SEQUENCE for all databases using the following SQL statement:

`ALTER TABLE sequence RENAME SEQUENCE;`

NB: Change the IP address or domain name in all URLs in the systemoptions table to that of the current server. 

## Database Alteration and Query Examples
To alter the data type of the COSTINGDATE field in the jobstatusandtracking table: `ALTER TABLE jobstatusandtracking MODIFY COSTINGDATE TIMESTAMP;`

To change the name of a table: `ALTER TABLE old_table_name RENAME new_table_name;`

To change the name of a table column: `ALTER TABLE jobmanageruser RENAME COLUMN MODULES_ID TO MODULE_ID;`

To change the name of the costingdate field in the jobstatusandtracking table: `ALTER TABLE jobstatusandtracking CHANGE costingdate COSTINGDATE TIMESTAMP;`

To query the jobstatusandtracking table: `SELECT costingdate, datecostingcompleted FROM jobstatusandtracking order by id desc;`