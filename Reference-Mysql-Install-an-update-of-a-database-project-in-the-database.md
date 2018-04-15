To install an update of a database project in the database, use the update plugin.
The following parameters are expected:

    -h, the hostname of the mysql database.
    -v, the version of the project to install.

I assume that that database project **example** is used.
Change into that directory.

    > cd example


On your command line, perform the following:

    > mynoora.py update -h=localhost -v=1.0.1


The command line will print out various actions, the following is shown.

    updating database 'orcl' on host 'localhost' using environment 'dev'
    /example/alter/1.0.1/orcl/dat/version.sql
    database 'orcl' updated.

- - -
## What did I just do? ##

You executed the NoOra plugin update. The update plugin installed the project in the database. The scripts contained in the alter/1.0.1 tree of the project were executed.