To install an update of a database project in the database, use the update plugin.
The following parameters are expected:

    -s, the oracle sid of the database to install the project in.
    -v, the version of the project to install.

I assume that that database project ''my_project_db'' is used.
Change into that directory.

    > cd my_project_db


On your command line, perform the following:

    > noora.py update -s=orcl -v=1.0.1


The command line will print out various actions, the following is shown.

    updating scheme 'apps' in database 'orcl' using environment 'dev'
    /alter/1.0.1/apps/dat/version.sql
    scheme 'apps' updated.
    compiling scheme 'apps' in database 'orcl' using environment 'dev'
    scheme 'apps' compiled.

- - -
## What did I just do? ##

You executed the NoOra plugin update. The update plugin installed the project in the database. The scripts contained in the alter/1.0.1 tree of the project were executed.