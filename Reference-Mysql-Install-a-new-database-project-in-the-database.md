To install a new project in the database use the create plugin.
The following parameters are expected :

    -h, the hostname of the mysql database.

    > mynoora.py create -h=localhost


The command line will print out various actions, the following is shown.

    creating database 'orcl' on host 'localhost' using environment 'dev'
    /example/create/orcl/ddl/tab/application_properties.sql
    /example/create/orcl/ddl/fct/get_property.sql
    /example/create/orcl/ddl/trg/application_properties_biu.sql
    /example/create/orcl/dat/version.sql
    /example/create/orcl/dat/dev/environment.sql
    database 'orcl' created.

- - -
## What did I just do? #

You executed the NoOra plugin create. The create plugin installs the project in the database. The scripts contained in the create tree of the project are executed.