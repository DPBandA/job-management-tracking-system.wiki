# Database Alteration Examples
To alter the data type of the COSTINGDATE field in the jobstatusandtracking table: `ALTER TABLE jobstatusandtracking MODIFY COSTINGDATE TIMESTAMP;`

To change the name of a table: `ALTER TABLE old_table_name RENAME new_table_name;`

To change the name of the costingdate field in the jobstatusandtracking table: `ALTER TABLE jobstatusandtracking CHANGE costingdate COSTINGDATE TIMESTAMP;`