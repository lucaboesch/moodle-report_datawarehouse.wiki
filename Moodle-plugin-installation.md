## Installation of the Moodle report_datawarehouse plugin

Install the Moodle plugin by putting the contents of https://github.com/lucaboesch/moodle-report_datawarehouse to

    {your/moodle/dirroot}/report/datawarehouse

.

(The following can be omitted: tests/ (if you're not going to test it with Behat), docs/

Afterwards, log in to your Moodle site as an admin and go to _Site administration >
Notifications_ to complete the installation.

Alternatively, you can run

    $ php admin/cli/upgrade.php

to complete the installation from the command line.

After successful installation under _Site administration > Reports_ there is an entry "Data warehouse reports".

![Site administration > Reports](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/reports_site_administration_page.png)

### Prepare the capabilities and web services

#### Web service backend user and rights

If you want to allow a user to access the files the data warehouse report generates, activate web services, activate a protocol and create a user with the appropriate capabilities. In detail:

In _Site administration > Advanced features_, make sure ”Enable web services” is clicked.

![Site administration > Advanced features](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/advanced_features_site_administration_page.png)

Under _Site administration > Server > Web services > Manage protocols_, enable ”REST protocol”.

![Site administration > Server > Web services > Manage protocols](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/manage_protocols_site_administration_page.png)

Under _Site administration > Server > Web services > External services_, there is a ”Report data warehouse functionalities” available. Click on "Edit".

![Site administration > Server > Web services > External services](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/external_services_site_administration_page.png)

Under _Site administration > Server > Web services > External services > Report data warehouse functionalities_, after clicking "Show more", enable "Can download files", in order that it's possible to access files with the web service.

![Site administration > Server > Web services > External services > Report data warehouse functions](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/report_data_warehouse_functions_site_administration_page.png)

If no modification is made, only managers and administrators are able to access the data warehouse report site on the URL report/datawarehouse of the Moodle installation. To grant other users access, it's best to create a custom role and equip that role with the required capabilities, and then assign this role to users.

To create such role, go to _Site administration > Permissions > Define roles_ and click "Add a new role", and then for "Use role or archetype", choose "No role" and click "Continue".

![Site administration > Permissions > Define roles](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/define_roles_site_administration_page.png)

For "Short name", choose something like "reportdatawarehouseuser", for "Custom full name", take "User of "Data warehouse reports". Set "Context types where this role may be assigned" to "System" and allow the capability "report/datawarehouse:view" as well as the capability  "report/datawarehouse:viewfiles" and click "Create this role".

![Site administration > Permissions > Define roles > Adding a new role](https://github.com/lucaboesch/moodle-report_datawarehouse/blob/main/docs/images/adding_reportdatawarehouseuser_role_site_administration_page.png)

Similarly to the above step, go to _Site administration > Permissions > Define roles >
Authenticated user > Edit_ and grant the role "Authenticated User" the capability "moodle/webservice:createtoken".

![Site administration > Permissions > Define roles > Manage role](https://github.com/lucaboesch/moodle-report_datawarehouse/blob/main/docs/images/manage_roles_createtoken_site_administration_page.png)

Now, go to _Site administration > Users > Accounts_ and click "Add a new user" and create a user you want to grant rights to access and list files in the report_datawarehouse data area.

![Site administration > Users > Accounts > Add a new user](https://github.com/lucaboesch/moodle-report_datawarehouse/blob/main/docs/images/adding_reportdatawarehouseuser_account_site_administration_page.png)

and then assign this role to users.

To grant this user the capabilities, go to _Site administration > Permissions > Assign system roles_ and click "User of "Data warehouse reports"".

![Site administration > Permissions > Assign system roles](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/assign_roles_in_system_permissions_site_administration_page.png)

In the following screen, choose the user in the right hand side select window and using the "<code>◀ Add</code>" button, move it over to the left hand side.

![Site administration > Permissions > Assign role 'User of "Data warehouse reports"' in System](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/assign_role_dwhwebservice_permissions_site_administration_page.png)


#### Web service token lookup

In the _User menu > Preferences_, click on "Security key".

![User menu > Preferences](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/user_preferences_security_keys.png)


The security key to use is the one in the line with the "Service" "Report data warehouse functionalities".

![User menu > Preferences](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/user_preferences_report_datawarehouse_security_key.png)
