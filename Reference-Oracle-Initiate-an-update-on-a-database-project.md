To initiate an update on an existing database project, the generate plugin is used.[[BR]]
The following parameters are valid:

    -v,  the version number for the update.

I assume that that database project ''my_project_db'' is used.
Change into that directory.

    > cd my_project_db


On your command line, perform the following:

    > noora.py generate
      version 1.0.1 created.


The generate plugin created the following standard project structure.

    my_project_db
    |-- project.conf
    `-- alter
        |-- 1.0.1
        |   `-- apps
        |       `-- dat
        |           `-- version.sql
        |       `-- ddl
        |           `-- cst
        |           `-- dbl
        |           `-- dir
        |           `-- fct
        |           `-- gra
        |           `-- idx
        |           `-- jar
        |           `-- lib
        |           `-- pkg
        |           `-- prc
        |           `-- scm
        |           `-- seq
        |           `-- syn
        |           `-- tab
        |           `-- trg
        |           `-- usr
        |           `-- vw
    `-- create


You will also notice that the generate plugin created the ''alter/1.0.1'' directory. This directory is called the version folder.
As no version was given during generate, NoOra generated the next possible version. In this case version 1.0.1.
The ''alter/1.0.1/apps/dat'' directory contains the project data scripts, the ''alter/1.0.1/apps/ddl'' directory contains the source code.

The -v option can be used to set the next version manually. For example:

    > noora.py generate -v=1.0.2
      version 1.0.2 created.

- - -
## What did I just do? ##

You executed the NoOra plugin generate. The generate plugin initiated an update in the database project folder.