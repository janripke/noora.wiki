# Introduction #
A database has structure (tables, indexes, sequences, etc...) and data (the actual records in the tables).
It's structure is usually designed by a database designer and the data is usually managed by a programmer. The programmer writes  procedures/functions that manipulate the data or import/export the data.

The database may be implemented ad hoc, meaning that building the structure is done manually and filling the database with data is either done by importing data using procedures, by using scripts that contain insert or update statements or executing statements manually.

Another method to implement the database is to take a programmatic approach. 
The database is considered to be a system that is created and maintained by using a “program”. 
Such a “program” consist of software that can (re)create and update the database.

Whichever method you choose, it will have its advantages and disadvantages. In this document we will focus on the programmatic approach and the (dis)advantages of that approach and leave the unstructured manual method for others to examine.

## Taking procedures to the database ##
We consider the database as a dynamic system. This system gets its data using “programs” (import procedures, web sites or services, etc...). Other programs/systems consume the data that is contained in the database (for example, a soap server or monitoring system) or produce data (for example a form in a website).

### why use a “program”? ###
Procedures allows for creating or updating of database in a reproducible way. Every time the database is recreated or updated, the resulting database is exactly the same.

This allows for:

    * the developer to create a package to either create or update a database
    * the tester to recreate a database as intended by the developer
    * the customer to inspect a tested database
    * the production database to be a copy of an inspected and tested version of the database.

This can be made possible by creating a single package that can be used in a development database, a test database, an acceptance database and the production database. In other words, the package is copied to all possible environments and will behave exactly the same. 

So, when a package is installed in a test environment and the tests are successful, then applying that same package to the production environment implies that the production environment is implicitly tested as well.
When one or more test fail, then a new -improved- package is created which will then be applied to the test database. If this package passes the tests, then the new package is copied to the production database as well.

### What is this “program”? ###
The program is an application implemented in python named NoOra.

It will operate on a special directory structure called a NoOra project. 
The project (directory structure) implements a create and update section that can be used to (re)create or update the database.
The create section contains the initial version of the database and the update section contains subsequent versions of the database.
Each section is subdivided to cater for schema, structure and data.

Normally the database is recreated in the development and test phase. The Acceptance and Production systems are normally updated.

## What is the difference between recreating and updating a database? ##
Recreate will create a new database. In case it already exist then it will first be dropped (remove all tables, indexes, procedures, etc...).

Updating a database is usually performed on databases that are already in use and need changes to the structure or data that is contained in that database.

# The different release life cycle phases #
The following life cycle phases are identified:

    * development phase (DEV phase)
    * test phase (TEST phase)
    * user acceptance phase (UAT phase)
    * production phase (PROD phase)

At least one database must exists for every phase.

The test phase is optional (but highly recommended) since the UAT database is normally used for testing as well.

### The development phase ###
This phase marks the start for all development, changes or updates with regard to the database.
Every developer has a private database and synchronization between these databases is done using a version control system. All changes to the database (structural and data) are saved as scripts into the NoOra project directory structure.

When development is finished, the content of the NoOra project is tagged in the version control system. This will be the basis for creating/updating the other phases, usually starting with the test phase.


### The test phase ###
This phase normally involves system testing. The system is tested without regards to any external systems.


### The uat phase ###
This phase is used by clients to perform acceptance tests.
Typically version 1 of the database may be tested by a client while the test database is used (internally) to test new features that are not exposed to the client yet.

### The production phase ###
This phase/database contains the '''live''' database.

### Which development database should I use? ###
As a single developer you own your development database and you are responsible for that database.
Teams have a choice. The team may use a single development database that is shared between the developers. Another choice is that every developer has a database of its own.

When a team of developers use one database per developer it may synchronize work using a version control system. Developers commit changes to the version control systems and the other developers update their working copy with the new changes from the version control system.

Packaging a new release that can be copied to another phase implies that all relevant changes are commited to the version control system and that the resulting -version- is tagged. The tagged version is then packaged and distributed.
In practice one team member will check-out the tagged version and recreate or update another phase (for instance the test phase, i.e. test database) with his local NoOra project.

## Reusable modules ##

An additional feature of NoOra is support for reusable modules. These modules contain standalone drop-in functionality that is not necessarily specific to your database. For instance, a logging module contains a package that enables log statements in your code, together with a log table that contains the logged statements.

## Life cycle phases in real life ##

A typical customer project may include the following phases:

* development phase, used by the programmers to develop the database
* test phase, where the test departments tests the database functionality. Interaction with external systems is not taken into account
* uat phase, where a system integration test is performed. In this phase the external systems will be taken into account
* production phase, where the '''live''' database is.