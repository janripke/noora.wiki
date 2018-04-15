To remove a database project from the database, the drop plugin is used.
The following parameters are expected:

    -h, the hostname of the mysql database.

I assume that that database project **example* is used.
Change into that directory.

    > cd example


On your command line, perform the following:

    > mynoora.py drop -h=localhost


The command line will print out various actions, the following is shown.

    dropping database 'orcl' on host 'localhost' using environment 'dev'
    /noora/src/org/noora/plugin/mysql/drop/vw/drop_views.sql
    /noora/src/org/noora/plugin/mysql/drop/tab/drop_tables.sql
    /noora/src/org/noora/plugin/mysql/drop/fct/drop_functions.sql
    database 'orcl' dropped.

- - -
## What did I just do? ##

You executed the NoOra plugin drop. The drop plugin removed the project from the database. 