The Drop Plugin is used when you want to remove the database project from the database.

- - -
### Usage ###
The NoOra Drop Plugin, executes the drop scripts of the configured objects, using the DROP_OBJECTS property variable of the *project.conf*, in this database 

---
#### remove a database project from the database. ####

To drop database project, the following parameters are expected:

    -s, the oracle sid of the database to remove the project from.
 
To drop the database project perform the following on your command line:

    > noora.py drop -s=orcl

---
### Command line parameters ###
The drop plugin has the following command line parameters:

    -s, the oracle sid of the database to remove the project from.
    [-u], the specific schema to drop.
---

### Constraints ###

The following constraints apply to the drop plugin:

| constraint | description
| --- | ---
| invalid oracle sid | the given oracle sid is not valid for this project.
| blocked oracle sid | the given oracle sid is blocked for dropping.
| invalid schema | the give schema is invalid for this project.


---
### Property variables ###

To drop a database project, the plugin uses property variables. These variables are configured in the *project.conf* contained in the root folder of the database project. 

The following variables are used:

| property | description
| --- | --- 
| ORACLE_SIDS | The valid oracle sids for this database project.
| BLOCKED_ORACLE_SIDS | the oracle sids blocked for drop.
| SCHEMES | the schemas to drop.
| ORACLE_USERS | the oracle users used to connect to the database.
| DROP_OBJECTS | the database objects to drop, reflecting the folders to scan for drop scripts.

A list of the available the variables can be found on the [Property variables](Reference-Oracle-Property-variables) pages.

--- 
### Module Dependencies ###
In order to function the Drop Plugin depends on the following modules

| module | description
| --- | ---
| app_prop | application properties module.

A list of the available the modules can be found on the [Modules](Modules) pages.


---

### Examples ###
To provide you with better understanding on some usages of the Drop Plugin, you can take a look into the following examples:

* [Remove a database project](Reference-Oracle-Remove-a-database-project)