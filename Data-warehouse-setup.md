## Setup of the Data warehouse part using an Oracle Academy Cloud Program service

Given that you are in possession of a Oracle cloud account–in this example here, a Oracle Academy Cloud Program–access, log in to your account.

![Oracle account login](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/oracle_cloud_login.png)

### Autonomous Data Warehouse

Using the left hand side navigation "Databases" entry, go to "Autonomous Data Warehouse".

![Navigation to "Autonomous Data Warehouse"](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/oracle_navigate_autonomous_data_warehouse.png)

Click the "Create Autonomous Database" button (don't be confused if, even though you've chosen the 'Autonomous Data Warehouse' button, the title reads 'Autonomous Database.' The two terms seem to be often used interchangeably).

!["Create Autonomous Database" button](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/oracle_create_autonomous_data_warehouse.png)

In the following page, choose a "Display name" as well as a "Database name" and create credentials for the "ADMIN" user. Under "License", choose "License included", and add a "Contact email" address and leave all other settings untouched.

![Create Autonomous Database page](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/oracle_create_new_autonomous_data_warehouse.png)

Then, wait until the state changes from "PROVISIONING" to "AVAILABLE". You also will be notified by mail.

After this, click the "Database actions" button and authenticate with the created credentials for user "ADMIN".

![Database actions page](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/oracle_autonomous_data_warehouse_database_actions.png)

Note that the following steps can also be done by running a query instead of performing manually by running the SQL script [create_users_and_schemas.sql](../blob/main/docs/queries/create_users_and_schemas.sql) (after having edited in the desired passwords). If you have created the users and schemas by script, continue the setup under the title [Pre-Authenticated Request URL enabled Object Storage Bucket](#pre-authenticated-request-url-enabled-object-storage-bucket).

When creating the users manually, scroll down to the "Administration" section, then click the "DATABASE USERS" tile.

![Database actions "Database users" tile](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/oracle_autonomous_data_warehouse_database_users_tile.png)

Then, using the "Create user" button, create five other users, named "MONITORING", "STAGING", "CLEANSING", "CORE" and "MART" which will then simultaneously also create eponymous schemas.

![ADMIN database user's "Create user" button](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/oracle_autonomous_data_warehouse_create_users_button.png)

Set "Graph" and "Web Access" to "On" and "Quota on tablespace DATA" to "UNLIMITED" and set credentials. 
!["Create user" panel](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/oracle_autonomous_data_warehouse_create_user_monitoring.png)

The ADMIN user and five additional users with their corresponding schemas are now available for use.

One additional thing is missing for successful transfer of query result data: the object storage bucket.

### Pre-Authenticated Request URL enabled Object Storage Bucket

Using the left hand side navigation "Storage" entry, go to "Buckets" under "Object Storage & Archive Storage".

![Navigation to "Storage"](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/oracle_cloud_buckets.png)

Click the "Create Bucket" button.

![Oracle cloud "Create bucket"](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/oracle_cloud_create_bucket_button.png)

Confirm the creation of the bucket, which will be named bucket-yyyymmdd-hhss (e.g. bucket-20230617-2232) containing the parameters of the current time, without making any changes to the overlay presented.

Make sure in the properties of the bucket, activate "Emit Object Events".

Then, to allow the desired data exchange, there is the need to activate Pre-Authenticated Requests. So, do click the according navigation link.

![Oracle Object Storage Bucket "Pre-Authenticated Requests" link](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/oracle_cloud_pre-authenticated-link.png)

And then click the "Create Pre-Authenticated Request" button.

![Oracle Object Storage Bucket "Create Pre-Authenticated Requests" button](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/oracle_cloud_pre-authenticated-button.png)

In the overlay, leave the settings as is, and set "Access Type" to "Permit objects reads and writes", and set "Expiration" to a date until data upload is required.

![Oracle Object Storage Bucket "Create Pre-Authenticated Requests"](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/oracle_cloud_pre-authenticated-request.png)

The resulting Pre-Authenticated Request URL is shown, and has to be copied.

![Oracle Object Storage Bucket Pre-Authenticated Request URL](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/oracle_cloud_pre-authenticated_request_url.png)

For later read access by the provided scripts, an Object Store Auth Token has to be created, as explained 
in https://www.oracle.com/webfolder/technetwork/tutorials/obe/cloud/adwc/OBE_Loading%20Your%20Data/loading_your_data.html although the menu entry is on a different place than explained in that document.

![Oracle Object Store Auth Token](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/oracle_cloud_bucket_auth_token.png)

As Database user STAGING, then run the following procedure.

```
begin

  DBMS_CLOUD.create_credential (

    credential_name => 'OBJ_STORE_CRED',

    username => '<your username>',

    password => '<your Auth Token>'

  ) ;

end;

/
```