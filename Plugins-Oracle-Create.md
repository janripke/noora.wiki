The Create Plugin is used when you want to install the create part of a database project in the database.

- - -
### Usage ###
The NoOra Create Plugin, executes the sql scripts contained under the create folder of a database project and installs them in a database, using the CREATE_OBJECTS property variable in the *project.conf* file, to determine the installation order and object types to install.

---
#### install the create part of a database project in the database. ####

To install the create part of a database project, the following parameters are expected:

    -s, the oracle sid of the database to install the project in.


    > noora.py create -s=orcl

---

### Command line parameters ###
The create plugin has the following command line parameters:

    -s, the oracle sid of the database to install the project in.
    [-u], the specific schema to create.
    [-e], the specific environment to use.
    [-nocompile], disable the compilation of packages, triggers and views.
    [-test], execute the defined unit tests after creation.

---
### Property variables ###

To install the create part of a database project, the plugin uses property variables. These variables are configured in the *project.conf* file contained under the root folder of the database project. 

The following variables are used:

| property | description
| --- | --- 
| ORACLE_SIDS | The valid oracle sids for this database project.
| SCHEMES | the schemas to create.
| DEFAULT_ENVIRONMENT | the environment to use, when no environment is given at the command line.
| ENVIRONMENTS | The valid environments defined for the database project.
| CREATE_OBJECTS | the database objects to create, reflecting the folders to scan for sql scripts.
| ORACLE_USERS | the oracle users used to connect to the database.

A list of the available the variables can be found on the [Property variables](Reference-Oracle-Property-variables) pages.

--- 
### Module Dependencies ###
In order to function the Create Plugin depends on the following modules

| module | description
| --- | ---
| app_prop | application properties module.

A list of the available the modules can be found on the [Modules](Modules) pages.

---

### Examples ###
To provide you with better understanding on some usages of the Create Plugin, you can take a look into the following examples:

* [Install a new project in the database.](Reference-Oracle-Install-a-new-project-in-the-database)