To initiate an update on an existing database project, the generate plugin is used.[[BR]]
The following parameters are valid:

    -v,  the version number for the update.

I assume that the database project **example** is used.
Change into that directory.

    > cd example


On your command line, perform the following:

    > mynoora.py generate
      version 1.0.1 created.


The generate plugin created the following standard project structure.

    example
    |-- myproject.conf
    `-- alter
        |-- 1.0.1
        |   `-- orcl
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


You will also notice that the generate plugin created the **alter/1.0.1** directory. This directory is called the version folder.
As no version was given during generate, NoOra guessed the next possible version. In this case version 1.0.1.
The **alter/1.0.1/orcl/dat** directory contains the project data scripts, the **alter/1.0.1/orcl/ddl** directory contains the source code.

The -v option can be used to set the next version manually. For example:

    > mynoora.py generate -v=1.0.3
      version 1.0.3 created.

- - -
## What did I just do? ##

You executed the NoOra plugin generate. The generate plugin initiated an update in the database project folder.