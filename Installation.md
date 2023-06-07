## Installation of the Moodle report_datawarehouse plugin

Install by putting the contents of https://github.com/lucaboesch/moodle-report_datawarehouse to

    {your/moodle/dirroot}/report/datawarehouse

Afterwards, log in to your Moodle site as an admin and go to _Site administration >
Notifications_ to complete the installation.

Alternatively, you can run

    $ php admin/cli/upgrade.php

to complete the installation from the command line.

After successful installation under _Site administration > Reports_ there is an entry "Data warehouse reports".

![Site administration > Reports](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/reports_site_administration_page.png)

### Prepare the capabilities and web services

If you want to allow a user to access the files the data warehouse report generates, activate web services, activate a protocol and create a user with the appropriate capabilities. In detail:

In _Site administration > Advanced features_, make sure ”Enable web services” is clicked.

![Site administration > Advanced features](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/advanced_features_site_administration_page.png)

Under _Site administration > Server > Web services > Manage protocols_, enable ”REST protocol”.

![Site administration > Server > Web services > Manage protocols](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/manage_protocols_site_administration_page.png)

Under _Site administration > Server > Web services > External services_, there is a ”Report data warehouse functionalities” available. Click on "Edit".

![Site administration > Server > Web services > External services](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/external_services_site_administration_page.png)

Under _Site administration > Server > Web services > External services > Report data warehouse functionalities_, after clicking "Show more", enable "Can download files", in order that it's possible to access files with the web service.

![Site administration > Server > Web services > External services > Report data warehouse functoins](https://raw.githubusercontent.com/lucaboesch/moodle-report_datawarehouse/main/docs/images/report_data_warehouse_functions_site_administration_page.png)
