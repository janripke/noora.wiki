The Generate Plugin is used when you want to create a new database project or to initiate an update of an existing database project.

- - -
### Usage ###
The NoOra Generate Plugin, attempts to create the files and directories of a database project.

---
#### create a new database project ####

To create a new database project, the following parameters are expected:

    -pr, the database project folder name.
    -h,  the hostname of the mysql database
    -d,  the database used in the mysql database
    -u,  the username in the mysql database to use for this project.
    -p,  the password in the mysql database to use for this project.
    -v,  the initial version of this database project.

 
To create the **example** database project perform the following on your command line:

    > mynoora.py generate -pr=example -h=localhost -d=orcl -u=apps -p=apps -v=1.0.0

---

#### Initiate an update of an existing database project ####

To initiate an update of an existing database, the following parameter(s) are availabe:

    * [-v], the version number used for the update

To initiate the next available version, perform the following on your command line:

    > mynoora.py generate

To initiate a specific version, perform the following on your command line:

    > mynoora.py generate -v=1.0.3

---
### Property variables ###

To generate database project, the plugin uses property variables. These variables are configured in the *project.conf* contained in the root folder of the database project. 

The following variables are used:

| property | description
| --- | --- 
| DEFAULT_VERSION | The version number used to create a new database, reflecting the create tree of the database project.
| VERSION_INSERT_STATEMENT | the sql statement used to store the create version of the database project in the database. This statement is used in the *version.sql* file when the database project is created. This file is created by the generate plugin.
| VERSION_UPDATE_STATEMENT| the sql statement used to store the update version of the database projectin the database. This statement is used in the *version.sql* file when the database project is updated. This file is created by the generate plugin.
| ENVIRONMENT_INSERT_STATEMENT | the sql statement used to store the environment name of the database project in the database. This statement is used in the *environment.sql* file when the database project is created. This file is created by the generate plugin.
| VERSION_DATABASE | the database that holds version number.
| ENVIRONMENTS | the environments defined for this database project.
| CREATE_OBJECTS | the object types used in the database project, reflecting the folder tree created in the ddl folder of the database project.

---
### Examples ###
To provide you with better understanding on some usages of the Generate Plugin, you can take a look into the following examples:

* [Create a new database project](Reference - Mysql - Create a new database project)
* [Initiate an update on a database project](Reference - Mysql - Initiate an update on a database project)