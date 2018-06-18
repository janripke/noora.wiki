
    > this page applies to release 1.0.2 and later.

The Recreate Plugin is used when you want to re-install the database project in your mysql database, up to the last version or a specific version. By default the last version is assumed.
This plugin is very useful when you want to test validity of your sql scripts in your development database or in a scenario that you use a build server for your database projects.

- - -
### Usage ###
The Mysql Recreate plugin, first drops the project in the database by executing the Drop Plugin. When finished the project is created in the database by using the Create Plugin and if needed the Update Plugin, depending on the version that is required.

---
#### recreate a project in the database. ###

To recreate a database project, the following parameters are expected:

    -h, the hostname of the mysql database


    > mynoora.py recreate -h=localhost

---

### Command line parameters ###
The recreate plugin has the following command line parameters:

    -h, the hostname of the mysql database
    [-d], the specific database to recreate.
    [-e], the specific environment to use.
    [-v], the version to update the database to.


---
### Property variables ###

To recreate a database project, the plugin uses property variables. These variables are configured in the **myproject.json** file contained under the root folder of your database project. 

The following variables are used:

| property | description
| --- | --- 
| MYSQL_HOSTS | The valid mysql hosts for this database project.
| DATABASE | the database to create.
| DEFAULT_ENVIRONMENT | the environment to use, when no environment is given at the command line.
| ENVIRONMENTS | The valid environments defined for the database project.
| BLOCKED_HOSTS | the mysql hosts blocked for drop.
| DROP_OBJECTS | the database objects to drop, reflecting the folders to scan for drop scripts.
| CREATE_OBJECTS | the database objects to create, reflecting the folders to scan for sql scripts.
| MYSQL_USERS | the mysql users used to connect to the database.

A list of the available the variables can be found on the [Property variables](Reference - Property variables) pages.

--- 
### Dependencies ###
In order to function the Recreate Plugin depends on the following the plugins

| plugin | description
| --- | ---
| Drop | remove a database project from the database.
| Create | install the create part of a database project in the database.
| Update | install an update part of a database project in the database.

A list of the available the plugins can be found on the [Plugins](Plugins) pages.


---

### Examples ###
To provide you with better understanding on some usages of the Create Plugin, you can examine the following examples:

* [Recreate a project in the database](Reference-Mysql-Recreate-a-project-in-the-database)