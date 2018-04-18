The Build Plugin is used to transform a database project into an installable component.
An installable component can be used in an another database project.

- - -
### Usage ###
The NoOra Build Plugin, create a zip file, the installable component, which can be used in other database projects. Put the installable component in the lib folder of the database project.

---
#### transform a database project into an installable component. ###

To create an installable component, the following parameters are expected:

    -v, the version of the database project to build.

On your command line, perform the following:

    > noora.py build -v=1.0.0

---

---
### Command line parameters ###
The build plugin has the following command line parameters:

    -v, the version of the database project to build.

---
### Property variables ###

To create an installable component, the plugin uses property variables. These variables are configured in the *project.conf* file contained under the root folder of the database project. 

The following variables are used:

| property | description
| --- | --- 
| COMPONENT_EXCLUDED_FILES | then files excluded from the build.
| COMPONENT_INSERT_STATEMENT | The sql statement used to create the version of the component in the database.
| COMPONENT_UPDATE_STATEMENT | The sql statement used to update the version of the component in the database
| COMPONENT_SELECT_STATEMENT | The sql statement used to select the version of the component in the database.
| COMPONENT_TARGET_FOLDER | The folder in which the installable component is created.
| SCHEMES | the schemas used to create the installable component.
| CREATE_OBJECTS | the database objects to build, reflecting the folders to scan for sql scripts.

A list of the available the variables can be found on the [Property variables](Reference-Oracle-Property-variables) pages.
