When NoOra installs a database project in the database, the version in the database is checked against the version of the update part to install. 

The property variable **VERSION_SELECT_STATEMENT** is used to retrieve the current version in the database. This version is checked against the version you try to install
This version is used to find the previous folder in your project. This is the previous version in your alter folder, or the value of the property variable **DEFAULT_VERSION**, reflecting initial version of the project.
If the version in the database does not match this version, the message invalid database version is returned.

The mentioned property variables can be found in the **project.conf** file. This file is found in the root of your database project. More information on property variables can be found on the [Property variables](Reference - Property variables) pages

---
### Possible solutions ###

* visualy inspect the previous version in your project folder. Does this version match the version in your database.

* if the version you want to install is the first version in your alter folder, check the value of the property variable **DEFAULT_VERSION** in the **project.conf**.

