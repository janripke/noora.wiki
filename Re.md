# Reference - Mysql - Create a new database project #
To start a new database project, the generate plugin is used.
The following parameters are expected:

    -pr, the database project folder name.
    -h,  the hostname of the mysql database
    -d,  the database used in the mysql database
    -u,  the username in the mysql database to use for this project.
    -p,  the password in the mysql database to use for this project.
    -v,  the initial version of this database project.


On your command line, perform the following:

    > mynoora.py generate -pr=example -h=localhost -d=orcl -u=apps -p=apps -v=1.0.0


You will notice that the generate plugin created a directory with the same name given as the -pr option. 
Change into that directory.

    > cd example
    

The generate plugin created the following standard project structure.

    example
    |-- myproject.conf
    `-- create
        |-- orcl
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


You will also notice that the generate plugin created the **orcl** directory with the same name given as the -d option. This folder is called the database folder.

The **create/orcl/dat** directory contains the project data scripts, the **create/orcl/ddl** directory contains the source code, and the **myproject.conf** is the project's Project configuration file.

- - -

## myproject.conf ###
The **myproject.conf** file is the core of a project's configuration in NoOra. It is a single configuration file that contains the majority of information required to build a project in just the way you want. 
This project's myproject.conf is:


     # The databases in the mysql server.
     DATABASES=['orcl']
     
     
     # The object folders scanned when removing database objects.
     # Used by the drop plugins, the scanned folders can be found under the plugin.
     # The order in the list reflects the order in which database objects are removed.
     DROP_OBJECTS=    ['scm','usr','vw','syn','trg','typ','tab','prc','fct','pkg','jar','seq','idx','dbl']

     # The object folders scanned during the creation of the database objects, typically create or update.
     # The folders under the create or alter folder(s).
     # The order in the list reflects the order in which database objects are created.
     CREATE_OBJECTS=     ['usr','dbl','lib','dir','scm','seq','syn','tab','cst','fct','prc','pkg','jar','vw','trg','idx','gra']

     # Contains the mysql hosts, with their corresponding database, username and password.
     MYSQL_USERS=[['localhost','orcl','apps','apps']]

     # The environment descriptor used, when no environment descriptor is given.
     # Normaly this is the development environment.
     DEFAULT_ENVIRONMENT='dev'

     # Contains a list of valid mysql server hosts for this database project. 
     MYSQL_HOSTS=['localhost']

     # Contains a list of blocked mysql server hosts. 
     # Blocked hosts can not be dropped. 
     # Normaly this variable contains the host of your production environment.
     BLOCKED_HOSTS=[]

     VERSION_DATABASE='orcl'

     # excluded extensions
     EXCLUDED_EXTENSIONS=['bak','~','pyc','log']

     # excluded folder
     EXCLUDED_FOLDERS=['.svn','hotfix']

     # excluded files
     EXCLUDED_FILES=['install.sql']

     # Environments available for this database project
     ENVIRONMENTS=['dev','test','uat','prod']

     # The database which controls the verioning of the database project.
     VERSION_DATABASE='orcl'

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

You executed the NoOra plugin generate. The generate plugin created the database project folder, the project tree and initiated the **myproject.conf** file.