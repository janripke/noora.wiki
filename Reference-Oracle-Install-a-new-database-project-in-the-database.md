To install a new project in the database use the create plugin.
The following parameters are expected :

    -s, the oracle sid of the database to install the project in.

    > noora.py create -s=orcl


The command line will print out various actions, the following is shown.

    creating scheme 'apps' in database 'orcl' using environment 'dev'
    /create/apps/ddl/lib/app_prop_1.0.0.zip
    /create/apps/dat/version.sql
    /create/apps/dat/dev/environment.sql
    scheme 'apps' created.
    compiling scheme 'apps' in database 'orcl' using environment 'dev'
    scheme 'apps' compiled.

- - -
## What did I just do? #

You executed the NoOra plugin create. The create plugin installs the project in the database. The scripts contained in the create tree of the project are executed.