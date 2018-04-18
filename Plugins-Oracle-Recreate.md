The Recreate Plugin is used when you want to re-install a database project in the database up to the last version or a specific version. By default the last version is assumed.

- - -
### Usage ###
The NoOra Recreate Plugin, first drops the project in the database by executing the Drop Plugin. When finished the project is created in the database by using the Create Plugin and if needed the Update Plugin, depending on the version that is required.

---
#### recreate a project in the database. ###

To recreate a database project, the following parameters are expected:

    -s, the oracle sid of the database to use for recreation.


    > noora.py recreate -s=orcl

---

### Command line parameters ###
The recreate plugin has the following command line parameters:

    -s, the oracle sid of the database to use for recreation.
    [-u], the specific schema to recreate.
    [-e], the specific environment to use.
    [-v] [-m], the version to update the database to.
    [-nocompile], disable the compilation of packages, triggers and views.
    [-test], execute the defined unit tests after recreation.


---
### Property variables ###

To recreate a database project, the plugin uses property variables. These variables are configured in the *project.conf* file contained under the root folder of the database project. 

The following variables are used:

| property | description
| --- | --- 
| ORACLE_SIDS | The valid oracle sids for this database project.
| SCHEMES | the schemas to create.
| DEFAULT_ENVIRONMENT | the environment to use, when no environment is given at the command line.
| ENVIRONMENTS | The valid environments defined for the database project.
| BLOCKED_ORACLE_SIDS | the oracle sids blocked for drop.
| DROP_OBJECTS | the database objects to drop, reflecting the folders to scan for drop scripts.
| CREATE_OBJECTS | the database objects to create, reflecting the folders to scan for sql scripts.
| ORACLE_USERS | the oracle users used to connect to the database.

A list of the available the variables can be found on the [Property variables](Reference-Oracle-Property-variables) pages.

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
To provide you with better understanding on some usages of the Recreate Plugin, you can take a look into the following examples:

* [Recreate a project in the database](Reference-Oracle-Recreate-a-project-in-the-database)