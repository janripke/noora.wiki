To start a new database project, the generate plugin is used.
The following parameter(s) are expected:

    -t,  the technology to use, in our case this is mysql.

On your command line, perform the following:

    > mynoora.py generate -t=mysql
      database : acme
      host [localhost] : localhost
      username : apps
      password : apps
      version [1.0.0] : 1.0.0


You will notice that the generate plugin created a directory with the name acme-db.
Change into that directory.

    > cd acme-db
    
The generate plugin created the following standard project structure.

    acme-db
    |-- myproject.json
    `-- create
        |-- acme
        |   `-- dat
        |       `-- dev
        |           `-- environment.sql
        |       `-- prod
        |           `-- environment.sql
        |       `-- test
        |           `-- environment.sql
        |       `-- uat
        |           `-- environment.sql
        |       `-- version.sql
        |   `-- ddl
        |       `-- cst
        |       `-- dbl
        |       `-- dir
        |       `-- fct
        |           `-- get_property.sql
        |       `-- gra
        |       `-- idx
        |       `-- jar
        |       `-- lib
        |       `-- pkg
        |       `-- prc
        |       `-- scm
        |       `-- seq
        |       `-- syn
        |       `-- tab
        |           `-- application_properties.sql
        |       `-- trg
        |           `-- application_properties_biu.sql
        |       `-- usr
        |       `-- vw


You will also notice that the generate plugin created the **acme** directory. This folder is called the database folder.

The **create/acme/dat** directory contains the project data scripts, the **create/acme/ddl** directory contains the source code, and the **myproject.json** is the project's Project configuration file.

- - -

## myproject.json ###
The **myproject.json** file is the core of a project's configuration in NoOra. It is a single configuration file that contains the majority of information required to build a project in just the way you want. 
This project's myproject.json look like this:


     # The databases in the mysql server.
     DATABASES=['acme']
     
     
     # The object folders scanned when removing database objects.
     # Used by the drop plugins, the scanned folders can be found under the plugin.
     # The order in the list reflects the order in which database objects are removed.
     DROP_OBJECTS=    ['scm','usr','vw','syn','trg','typ','tab','prc','fct','pkg','jar','seq','idx','dbl']

     # The object folders scanned during the creation of the database objects, typically create or update.
     # The folders under the create or alter folder(s).
     # The order in the list reflects the order in which database objects are created.
     CREATE_OBJECTS=     ['usr','dbl','lib','dir','scm','seq','syn','tab','cst','fct','prc','pkg','jar','vw','trg','idx','gra']

     # Contains the mysql hosts, with their corresponding database, username and password.
     MYSQL_USERS=[['localhost','acme','apps','apps']]

     # The environment descriptor used, when no environment descriptor is given.
     # Normaly this is the development environment.
     DEFAULT_ENVIRONMENT='dev'

     # Contains a list of valid mysql server hosts for this database project. 
     MYSQL_HOSTS=['localhost']

     # Contains a list of blocked mysql server hosts. 
     # Blocked hosts can not be dropped. 
     # Normaly this variable contains the host of your production environment.
     BLOCKED_HOSTS=[]

     VERSION_DATABASE='acme'

     # excluded extensions
     EXCLUDED_EXTENSIONS=['bak','~','pyc','log']

     # excluded folder
     EXCLUDED_FOLDERS=['.svn','hotfix']

     # excluded files
     EXCLUDED_FILES=['install.sql']

     # Environments available for this database project
     ENVIRONMENTS=['dev','test','uat','prod']

     # The database which controls the verioning of the database project.
     VERSION_DATABASE='acme'

     VERSION_UPDATE_STATEMENT="update application_properties set value='<version>' where name='application.version';"
     VERSION_INSERT_STATEMENT="insert into application_properties(name,value) values ('application.version','<version>');"
     VERSION_SELECT_STATEMENT="select value into l_value from application_properties where name='application.version';"
     ENVIRONMENT_INSERT_STATEMENT="insert into application_properties(name,value) values ('application.environment','<environment>');"
     ENVIRONMENT_SELECT_STATEMENT="select value into l_value from application_properties where name='application.environment';"

     # Reflects the create version of the database project.
     DEFAULT_VERSION='1.0.0'

     PLUGINS=['org.noora.plugin.mysql.create.CreatePlugin.CreatePlugin'
             ,'org.noora.plugin.mysql.drop.DropPlugin.DropPlugin'
             ,'org.noora.plugin.mysql.update.UpdatePlugin.UpdatePlugin'
             ,'org.noora.plugin.mysql.generate.GeneratePlugin.GeneratePlugin']

- - -
## What did I just do? ##

You executed the NoOra plugin generate. The generate plugin created the database project folder, the project tree and initiated the **myproject.json** file.