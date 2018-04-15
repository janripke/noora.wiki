I assume that that database project *'my_project_db'* is used. See [Create a new database project](Reference - Create a new database project) to create this project.

    > cd my_project_db

---
#### create the package header file of the unittest ####

Create a new package header file named ut_app_prop.pkh under the create/apps/ddl/pkg folder.

    > cd create/apps/ddl/pkg
    > vi ut_app_prop.pkh

Paste the code below into the package header file and save the file.

    #!/usr/bin/sql
    create or replace package ut_app_prop as

      procedure t_version_pass;

    end ut_app_prop;
    /

---
#### create the package body file of the unittest ####

Create a new package body file named ut_app_prop.pkb under the create/apps/ddl/pkg folder.

    > cd create/apps/ddl/pkg
    > vi ut_app_prop.pkb

Paste the code below into the package body file and save the file.

    #!/usr/bin/sql
    create or replace package body ut_app_prop as
    
      M_PACKAGE_NAME    constant varchar2(50) := lower($$plsql_unit);
    
      procedure t_version_pass is
      
        l_version    varchar2(256);
      
      begin
        l_version := app_prop.get_property('application_version');
        ut_assert.equals(l_prc_name || ' invalid version ', l_version, '1.0.0');
      
        rollback;
    
      
      end t_version_pass;
    
    end ut_app_prop;
    /

---
   The following folder structure is excepted.  


     my-project-db
    |-- project.conf
    `-- create
        |-- apps
        |   `-- dat
        |       `-- dev
        |           `-- environment.sql
        |       `-- prod
        |           `-- environment.sql
        |       `-- test
        |           `-- environment.sql
        |       `-- uat
        |           `-- environment.sql
        |       `-- version.sql
        |   `-- ddl
        |       `-- cst
        |       `-- dbl
        |       `-- dir
        |       `-- fct
        |       `-- gra
        |       `-- idx
        |       `-- jar
        |       `-- lib
        |           `-- app_prop_1.0.0.zip
        |       `-- pkg
        |           `-- ut_app_prop.pkb
        |           `-- ut_app_prop.pkh
        |       `-- prc
        |       `-- scm
        |       `-- seq
        |       `-- syn
        |       `-- dev
        |       `-- tab
        |       `-- trg
        |       `-- usr
        |       `-- vw
