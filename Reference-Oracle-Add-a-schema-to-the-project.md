In this example, i will add the schema called **web** to the project.

I assume that that database project **'my_project_db'** is used. See [Create a new database project](Reference - Create a new database project) to create this project.

    > cd my_project_db

---
#### add the schema to the property variable SCHEMES in your project.conf ####

    SCHEMES=[...,'web']

---
#### add the schema to the property variable ORACLE_USERS in your project.conf ####

    ORACLE_USERS=[..., ['orcl','web','web','web']]


---
#### create the schema folders  ####

create the schema folders under the create folder of your project

    > cd create
    > mkdir web

--- 

     my-project-db
    |-- project.conf
    `-- create
        |-- apps
        |-- web
        |   `-- dat
        |   `-- ddl
        |       `-- cst
        |       `-- dbl
        |       `-- dir
        |       `-- fct
        |       `-- gra
        |       `-- idx
        |       `-- jar
        |       `-- lib
        |       `-- pkg
        |       `-- prc
        |       `-- scm
        |       `-- seq
        |       `-- syn
        |       `-- dev
        |       `-- tab
        |       `-- trg
        |       `-- usr
        |       `-- vw

