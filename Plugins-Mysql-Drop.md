The Mysql Drop plugin is used when you want to remove the database project from your mysql database.

- - -
### Usage ###
The Mysql Drop plugin, executes the drop scripts of the configured objects, using the DROP_OBJECTS property variable in the file **myproject.json**, contained in the root of your database project 

---
#### remove a database project from the database. ####

To drop database project, the following parameters are expected:

    -h, the hostname of the mysql database
 
To drop the database project perform the following on your command line:

    > mynoora.py drop -h=localhost

---
### Command line parameters ###
The drop plugin has the following command line parameters:

    -h, the hostname of the mysql database
    [-d], the specific database to drop.
---

### Constraints ###

The following constraints apply to the drop plugin:

| constraint | description
| --- | ---
| invalid hostname | the given hostname is not valid for this project.
| blocked hostname | the given hostname is blocked for dropping.
| invalid database | the give database is invalid for this project.


---
### Property variables ###

To drop a database project, the plugin uses property variables. These variables are configured in the file **myproject.json** contained in the root folder of the database project. 

The following variables are used:

| property | description
| --- | --- 
| MYSQL_HOSTS | The valid hostnames for this database project.
| BLOCKED_HOSTS | the hostnames blocked for drop.
| DATABASES | the databases to drop.
| MYSQL_USERS | the mysql users used to connect to the database.
| DROP_OBJECTS | the database objects to drop, reflecting the folders to scan for drop scripts.

A list of the available the variables can be found on the [Property variables](Reference - Property variables) pages.

--- 
### Module Dependencies ###
In order to function the Drop Plugin depends on the following modules

| module | description
| --- | ---
| | 

A list of the available the modules can be found on the [Modules](Modules) pages.


---

### Examples ###
To provide you with better understanding on some usages of the Drop Plugin, you can examine the following examples:

* [Remove a database project](Reference-Mysql-Remove-a-database-project)