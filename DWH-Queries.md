## Queries to be run in the Data Warehouse part of the system using the Data Warehouse report

### Prepare the Data Warehouse areas to receive data from the Moodle Datawarehouse report

If set up according to the documentation so far, a data warehouse with five schemas, "MONITORING", "STAGING", "CLEANSING", "CORE" and "MART" does exist.

In those schemas, in order to receive the data from the runs of the Moodle queries for the quiz and assignment activity, the according database tables have to be set up beforehand. This section of the documentation deals with those preliminary proceedings.

As user ADMIN, do run the queries [create_all_tables.sql](../blob/main/docs/queries/create_all_tables.sql).

<!--- To enter the frontend to access the worksheet to insert the query to run to create the tables, first access the database as user ADMIN and then change to the STAGING user and STAGING schema with the "Open in new tab" option in a user tile.

![Oracle Cloud Autonomous Data Warehouse user tiles "Open in new tab"](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/oracle_cloud_change_user.png)

As user STAGING, open the SQL Database Actions frontend.
![Navigation to "SQL"](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/oracle_cloud_sql_tile.png)

Run the content of the SQL script [create_staging_area_tables.sql](../blob/main/docs/queries/create_staging_area_tables.sql).

As user CLEANSING, open the SQL Database Actions frontend and run the content of the SQL script [create_cleansing_area_tables.sql](../blob/main/docs/queries/create_cleansing_area_tables.sql).

As user CORE, open the SQL Database Actions frontend and run the content of the SQL script [create_core_area_tables.sql](../blob/main/docs/queries/create_core_area_tables.sql).

As user MART, open the SQL Database Actions frontend and run the content of the SQL script [create_mart_area_tables.sql](../blob/main/docs/queries/create_mart_area_tables.sql).

As user MONITORING, open the SQL Database Actions frontend and run the content of the SQL script [create_monitoring_area_tables.sql](../blob/main/docs/queries/create_monitoring_area_tables.sql). --->

### Prepare the Data Warehouse procedures for transferring data from one area to the next one.

There should be no reason those steps would not work using the Oracle Cloud frontend.
Nonetheless, the Oracle SQLDeveloper standalone application might be more suited to perform the following steps. 

To connect the application to the Oracle Cloud instance, a connection is necessary, which is done through a wallet.
In order to download that wallet, click the "Database connection" button on the Oracle Cloud Autonomous Data Warehouse.

![Oracle Cloud Autonomous Data Warehouse "Database connection" button](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/oracle_autonomous_data_warehouse_database_connection.png)

Download the wallet whilst giving it a password.

![Oracle Cloud Autonomous Data Warehouse Database connection "Download wallet"](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/oracle_autonomous_data_warehouse_download_wallet.png)

Then, on SQLDeveloper, create a new database connection and give it a name, provide the ADMIN credential, choose "Connection Type": "Cloud Wallet" and provide the downloaded wallet's ZIP file.

![SQLDeveloper connect Cloud Wallet](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/sqldeveloper_connect_cloud_wallet.png)

Make a connection for each one of the users "MONITORING", "STAGING", "CLEANSING", "CORE" and "MART" as well in order to be able to user SQLDeveloper also on behalf of those users.

As user ADMIN, then, run [create_all_procedures.sql](../blob/main/docs/queries/create_all_procedures.sql)

<!--- 
First, as user ADMIN, grant the user STAGING some rights by running the following SQL commands: [grant_admin_needed_rights_to_staging.sql](../blob/main/docs/queries/grant_admin_needed_rights_to_staging.sql).
Then, as user MONITORING, grant the user STAGING, CLEANSING, AND CORE some rights by running the following SQL commands: [grant_monitoring_needed_rights_to_others.sql](../blob/main/docs/queries/grant_monitoring_needed_rights_to_others.sql).

As user STAGING, open the SQL Database Actions frontend and run the content of the PLSQL script [load_quiz_file_to_stag.plsql](../blob/main/docs/queries/load_quiz_file_to_stag.plsql) making sure a value for the l_CREDENTIAL_NAME (your tenancy name e.g. lucaboesch) has been filled in in line 24 beforehand. Then, run the content of the SQL script [grant_to_load_quiz_file_to_stag.sql](../blob/main/docs/queries/grant_to_load_quiz_file_to_stag.sql) in order that it can later be run from a central procedure.

As user CLEANSING, open the SQL Database Actions frontend and run the content of the PLSQL script [transfer_quiz_stag_to_clean.plsql](../blob/main/docs/queries/transfer_quiz_stag_to_clean.plsql). Then, run the content of the SQL script [grant_to_transfer_quiz_stag_to_clean.sql](../blob/main/docs/queries/grant_to_transfer_quiz_stag_to_clean.sql) in order that it can later be run from a central procedure.

As user CORE, open the SQL Database Actions frontend and run the content of the PLSQL script [transfer_quiz_clean_to_core.plsql](../blob/main/docs/queries/transfer_quiz_clean_to_core.plsql). Then, run the content of the SQL script [grant_to_transfer_quiz_clean_to_core.sql](../blob/main/docs/queries/grant_to_transfer_quiz_clean_to_core.sql) in order that it can later be run from a central procedure.

As user MART, open the SQL Database Actions frontend and run the content of the PLSQL script [transfer_quiz_core_to_mart.plsql](../blob/main/docs/queries/transfer_quiz_core_to_mart.plsql). Then, run the content of the SQL script [grant_to_transfer_quiz_stag_to_clean.sql](../blob/main/docs/queries/grant_to_transfer_quiz_core_to_mart.sql) in order that it can later be run from a central procedure.

Finally, as user MONITORING, run the content of the PLSQL script [function_lookup_loadid.plsql](../blob/main/docs/queries/function_lookup_loadid.plsql) to create the lookup_loadid function and run the content of the PLSQL script [load_quiz_file.plsql](../blob/main/docs/queries/load_quiz_file.plsql) resulting in the LOAD_QUIZ_FILE procedure providing as parameters the first part and the second part of the Object Storage Bucket file to create the load_quiz_file procedure which steers and overviews the complete data load.

![SQLDeveloper run LOAD_QUIZ_FILE](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/sqldeveloper_run_load_quiz_file.png)
--->

### Process data received to the Object Storage Bucket to be imported into the Data Warehouse

In SQLDeveloper, as user MONITORING, run the content of the PLSQL script [load_quiz_file.plsql](../blob/main/docs/queries/load_quiz_file.plsql) resulting in the LOAD_QUIZ_FILE procedure providing as parameters the first part and the second part of the Object Storage Bucket file to create the load_quiz_file procedure which steers and overviews the complete data load.

![SQLDeveloper run LOAD_QUIZ_FILE](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/sqldeveloper_run_load_quiz_file.png)

