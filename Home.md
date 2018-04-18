## ![noora logo](https://a.fsdn.com/allura/p/noora/icon)
NoOra is a database deployment tool which can be used to automate the database deployment cycle and is designed for agile and or devops teams.

The supported database platforms are Oracle, Mysql and Mssql.

The support for Postgresql is work in progress. Feedback is more then welcome.

To promote portability and productivity NoOra applies a pattern to develop and install of [Mysql](http://www.mysql.com) , [Mssql](https://nl.wikipedia.org/wiki/Microsoft_SQL_Server) and [Oracle](http://www.oracle.com) database projects,

The concept is simple. A fixed folder structure is used on your file system. Put your [sql](http://en.wikipedia.org/wiki/SQL) scripts in the corresponding [object folder](Reference-Object-types) and NoOra knows how to install them. No operation system specific scripting, like [shell](http://en.wikipedia.org/wiki/Shell_script) or [batch](http://en.wikipedia.org/wiki/Batch_file) scripts, is required. 

You can install Packages,Tables,.. and data. An installation can be made environment specific, if you have more then one database. Multiple schema's are also supported.

NoOra is written in [Python](http://www.python.org) and can be used on multiple operating systems like [Unix](http://en.wikipedia.org/wiki/Unix), [Linux](http://en.wikipedia.org/wiki/Linux), [Mac](http://en.wikipedia.org/wiki/Mac_OS) and [Windows](http://en.wikipedia.org/wiki/Microsoft_Windows).

NoOra is a [plugin](http://en.wikipedia.org/wiki/Plug-in_%28computing%29) based system. For example plugins for dropping, recreation and executing unit tests are available.

The configuration of your database project is fixed in one configuration file, called **project.conf** (oracle), **myproject.json** (mysql, mssql). This file can be found in the root folder of your database project.


* [White paper](Whitepaper)
* [Download](Download)
* [Quick Start, using the command line tool](Quick Start, using the command line tool)
* Quick Start, using the gui?
* [Reference Guide](Reference)
* [Plugins](Plugins)
* [Modules](Modules)
* [Features](Features)
* [Getting Help](Getting-Help)
* [Frequently asked questions](FAQ)

## Donations ##
Please help us with the development of the NoOra database project installer.

You can help us by earning free bitcoins for yourself and use NoOra as the referral. In this way you will earn bitcoins and NoOra will be funded. No strings attached.

* Create a Bitcoin Wallet, https://blockchain.info/wallet
* Create a Bitcoin address in your wallet.
* Create a freebitcoin account and use NoOra as the referral
http://freebitco.in/?r=64464
* Roll and donate.


## Screenshots ##
[[project_screenshots]]


## Authors ##
[[project_admins]]
[[download_button]]
