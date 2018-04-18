The Unittest Plugin is used when you want to execute the unittests of the project in the database.

- - -
### Usage ###
The NoOra Unittest Plugin, executes the unittests of the project in the database. When a unittest fails, NoOra failes and reports the error that was generated.


---
#### execute the unittests in the database. ###

To execute the unittests in the database, the following parameters are expected:

    -s, the oracle sid of the database to use for unittesting.


    > noora.py unittest -s=orcl

---

### Command line parameters ###
The recreate plugin has the following command line parameters:

    -s, the oracle sid of the database to use for unittesting.
    [-u], the specific schema to use for unittesting.


---
### Property variables ###

To recreate a database project, the plugin uses property variables. These variables are configured in the *project.conf* file contained under the root folder of the database project. 

The following variables are used:

| property | description
| --- | --- 
| ORACLE_SIDS | The valid oracle sids for this database project.
| SCHEMES | the schemas to unittest.
| ORACLE_USERS | the oracle users used to connect to the database.

A list of the available the variables can be found on the [Property variables](Reference-Oracle-Property-variables) pages.

--- 
### Module Dependencies ###
In order to function, the Unittest Plugin depends on the following modules

| module | description
| --- | ---
| app_prop | application properties module.
| ut_run | unittest module.

A list of the available the modules can be found on the [Modules](Modules) pages.


---

### Examples ###
To provide you with better understanding on some usages of the Create Plugin, you can take a look into the following examples:

* [Create a unittest, using ut_run](Reference-Oracle-Create-a-unittest,-using-ut_run)
* [Executing unittests in the database](Reference-Oracle-Executing-unittests-in-the-database)
