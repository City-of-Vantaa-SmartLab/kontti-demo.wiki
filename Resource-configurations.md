## Resource Configurations
This feature allows for adding a customization for resources.
The resource configurations are added and then linked to the wanted resources.
They are designed to show the user a picture, a price, a description and a list defined on the resource configuration.

As of "Second release" the pictures have to be added manually to uploads/arrangements/ with a name corresponding to the resource configuration's id (conf_id) in .png format (example: 1.png) as an image upload feature for them has not been added.

### Description
Resource configurations contain 4 database entries that have to be defined.

* name
* description
* furniturelist
* price

furniturelist will create an unordered ul-list based on linebreaks, this is usually shown whenever resource configurations are displayed.

### Files
Saved/edited for Database:
* \Pages\Reservation\ExistingReservationPage.php
* \Pages\Reservation\NewReservationPage.php

Functions, db queries:
* \Pages\mod\resource_conf_queries.php

Shown:
* tpl\dashboard.tpl
* tpl\Reservation\view.tpl
* tpl\Reservation\create.tpl
* tpl\manage_resource_confs.tpl
* tpl\Admin\Resources.tpl
