## Queries to be run in the Data Warehouse part of the system using the Data Warehouse report

### Prepare the Data Warehouse areas to receive data from the Moodle Datawarehouse report

If set up according to the documentation so far, a data warehouse with five schemas, "MONITORING", "STAGING", "CLEANSING", "CORE" and "MART" does exist.

In those schemas, in order to receive the data from the runs of the Moodle queries, the according database tables have to be set up beforehand. This section of the documentation deals with those preliminary proceedings.

To access the frontend to access the worksheet to insert the query to run to create the tables, first access the database as user ADMIN and then change to the STAGING user and STAGING schema with the "Open in new tab" option in a user tile.
![Oracle Cloud Autonomous Data Warehouse user tiles "Open in new tab"](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/oracle_cloud_change_user.png)

As user CLEANSING, run the commands 
![Navigation to "SQL"](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/oracle_cloud_sql_tile.png)
