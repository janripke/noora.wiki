The Update Plugin is used when you want to install a specific update part of a database project in the database.

- - -
### Usage ###
The NoOra Update Plugin, executes the sql scripts contained under the update folder followed by the given version number of a database project and installs them in a database, using the CREATE_OBJECTS property variable in the **myproject.conf** file, to determine the installation order and object types to install.

---
#### install an update of a database project in the database ####

To install an update of a database project in the database, the following parameters are expected:

    -h, the hostname of the mysql database.
    -v, the version of the project to install.

On your command line, perform the following:

    > mynoora.py update -h=localhost -v=1.0.1

---
### Command line parameters ###
The update plugin has the following command line parameters:

    -h, the hostname of the mysql database.
    -v, the version of the project to install.
    [-d], the specific database to install.
    [-e], the specific environment to use.

---
### Property variables ###

To install an update of a database project, the plugin uses property variables. These variables are configured in the *project.conf* file contained under the root folder of the database project. 

The following variables are used:

| property | description
| --- | --- 
| HOSTNAMES | The valid hostnames for this database project.
| DATABASES | the database to update.
| DEFAULT_ENVIRONMENT | the environment to use, when no environment is given at the command line.
| ENVIRONMENTS | The valid environments defined for the database project.
| CREATE_OBJECTS | the database objects to create, reflecting the folders to scan for sql scripts.
| MYSQL_USERS | the mysql users used to connect to the database.
| VERSION_SCHEME | The scheme that contains the version of the database project in the database.
| VERSION_SELECT_STATEMENT | The sql statement used to select the version of the database project in the database.
| ENVIRONMENT_SELECT_STATEMENT | The sql statement used to select the environment of the database project in the database.

A list of the available the variables can be found on the [Property variables](Reference - Property variables) pages.

--- 
### Module Dependencies ###
In order to function the Update Plugin depends on the following modules

| module | description
| --- | ---
|  | 
A list of the available the modules can be found on the [Modules](Modules) pages.


---

### Examples ###
To provide you with better understanding on some usages of the Update Plugin, you can take a look into the following examples:

* [Install an update of a database project in the database.](Reference - Mysql - Install an update of a database project in the database)