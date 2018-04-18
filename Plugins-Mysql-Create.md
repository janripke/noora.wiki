The Create Plugin is used when you want to install the create part of a database project in the database.

- - -
### Usage ###
The NoOra Create Plugin, executes the sql scripts contained under the create folder of a database project and installs them in a database, using the CREATE_OBJECTS property variable in the **myproject.conf** file, to determine the installation order and object types to install.

---
#### install the create part of a database project in the database. ####

To install the create part of a database project, the following parameters are expected:

    -h, the hostname of the mysql database


    > mynoora.py create -h=localhost

---

### Command line parameters ###
The create plugin has the following command line parameters:

    -h, the oracle sid of the database to install the project in.
    [-d], the specific database to create.
    [-e], the specific environment to use.

---
### Property variables ###

To install the create part of a database project, the plugin uses property variables. These variables are configured in the **myproject.conf** file contained under the root folder of the database project. 

The following variables are used:

| property | description
| --- | --- 
| HOSTNAMES | The valid hostnames for this database project.
| DATABASES | the databases to create.
| DEFAULT_ENVIRONMENT | the environment to use, when no environment is given at the command line.
| ENVIRONMENTS | The valid environments defined for the database project.
| CREATE_OBJECTS | the database objects to create, reflecting the folders to scan for sql scripts.
| MYSQL_USERS | the mysql users used to connect to the database.

A list of the available the variables can be found on the [Property variables](Reference - Property variables) pages.

--- 
### Module Dependencies ###
In order to function the Create Plugin depends on the following modules

| module | description
| --- | ---
| | 

A list of the available the modules can be found on the [Modules](Modules) pages.

---

### Examples ###
To provide you with better understanding on some usages of the Create Plugin, you can take a look into the following examples:

* [Install a new project in the database.](Reference-Mysql-Install-a-new-database-project-in-the-database)