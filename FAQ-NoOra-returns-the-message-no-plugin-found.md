When NoOra is started it searches for the database project configuration file (*project.conf* , *myproject.json*) in the current folder. The property variable PLUGINS is used to load the available plugins for this database project.

If the project configuration file can not be found in the current folder or the property variable PLUGINS is not set the message no plugins found is returned. See the [property variables](Reference - Property variables) pages for more information.

---
### Possible solutions ###

* The project configuration file (*project.conf*, *myproject.json*) is not found, make sure you are in the root folder of your database project. 
* NoOra is not correctly installed, make sure it is your PATH. See the [Download](Download) pages for the installation instructions.