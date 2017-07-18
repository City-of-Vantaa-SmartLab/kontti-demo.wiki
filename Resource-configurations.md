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
Saved/edited for Database by users:
* \Pages\Reservation\ExistingReservationPage.php
* \Pages\Reservation\NewReservationPage.php

Functions, db queries:
* \Pages\mod\resource_conf_queries.php

Shown:
* tpl\dashboard.tpl  
First thing the user sees when logging in, contains a listing of all the resource configurations.
* tpl\Reservation\view.tpl  
Shows the selected resource configuration for a reservation, only visible for resource admins.
* tpl\Reservation\create.tpl  
Selection form and resource configuration information shown to a user.
* tpl\Admin\Resources\manage_resource_confs.tpl  
Admin view for editing resource configurations.
* tpl\Admin\Resources\manage_resources.tpl  
Resources page contains the gui for adding and removing a link between a resource and a resource configuration.

Save/edit/remove for Database by admin:
* add_resourceconf.php  
Logic for adding a new resource configuration
* add_resourceconflink.php  
Logic for adding a link between resource and a resource configuration
* remove_resourceconf.php  
Logic for removing a resource configuration.
* remove_resourceconflink.php  
Logic for removing a link between a resource and a resource configuration.
* update_resourceconf.php  
Logic for updating a resource configuration.


