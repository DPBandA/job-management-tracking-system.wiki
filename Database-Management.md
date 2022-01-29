# Database Alteration and Query Examples
To alter the data type of the COSTINGDATE field in the jobstatusandtracking table: `ALTER TABLE jobstatusandtracking MODIFY COSTINGDATE TIMESTAMP;`

To change the name of a table: `ALTER TABLE old_table_name RENAME new_table_name;`

To change the name of a table column: `ALTER TABLE jobmanageruser RENAME COLUMN MODULES_ID TO MODULE_ID;`

To change the name of the costingdate field in the jobstatusandtracking table: `ALTER TABLE jobstatusandtracking CHANGE costingdate COSTINGDATE TIMESTAMP;`

To query the jobstatusandtracking table: `SELECT costingdate, datecostingcompleted FROM jobstatusandtracking order by id desc;`