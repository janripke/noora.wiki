To execute the unittests in the database, use the unittest plugin.
The following parameters are expected:

    -s, the oracle sid of the database to use for unittesting.

I assume that the database project *'my_project_db'* is used.
Change into that directory.

    > cd my_project_db


On your command line, perform the following:

    > noora.py unittest -s=orcl 


The command line will print out various actions, the following is shown.

    executing unit tests for scheme 'apps' in database 'orcl'
    unit tests for scheme 'apps' executed.

- - -
## What did I just do? ##

You executed the NoOra plugin unittest. The unittest plugin executed the unittests in the database.