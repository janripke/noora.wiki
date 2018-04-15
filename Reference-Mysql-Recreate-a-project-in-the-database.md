
    > this page applies to release 1.0.2 and later.



To recreate a database project in the database, the recreate plugin is used.
The following parameters are expected:

    -h, the hostname of the mysql database.

I assume that that database project **example** is used.
Change into that directory.

    > cd example


On your command line, perform the following: 


    > mynoora.py recreate -h=localhost


The command line will print out various actions, the following is shown.

    dropping database 'orcl' on host 'localhost' using environment 'dev'
    /noora/plugin/mysql/drop/vw/drop_views.sql
    /noora/plugin/mysql/drop/tab/drop_tables.sql
    /noora/plugin/mysql/drop/fct/drop_functions.sql
    database 'orcl' dropped.
    creating database 'orcl' on host 'localhost' using environment 'dev'
    /example/create/orcl/ddl/tab/application_properties.sql
    /example/create/orcl/ddl/fct/get_property.sql
    /example/create/orcl/ddl/trg/application_properties_biu.sql
    /example/create/orcl/dat/version.sql
    /example/create/orcl/dat/dev/environment.sql
    database 'orcl' created.


## What did I just do? ##

You executed the NoOra plugin recreate. The recreate plugin recreated the project in the database. The scripts contained in the create tree of the project were executed.