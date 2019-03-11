So here's the scenario: you love Metabase. It's changed your life. But you have some data in Visual Fox Pro '98 database and you need to make charts with it, and it might be a while before the core Metabase team writes a driver for you. No problem! Writing one yourself is easy, and might even be fun, as this guide will hopefully show you.

**IMPORTANT NOTE**: Metabase driver architecture has changed significantly for the 0.32 release as part of a [project to make it truly possible to ship 3rd party drivers as separate plugins](https://github.com/metabase/metabase/pull/9087). Make sure you're developing your driver against 0.32.0 or above to ensure future compatibility. (At the time of this writing, December 2018, 0.32 hasn't shipped yet, so you should develop against `master`.)

**IMPORTANT NOTE 2**: I am still in the process of writing this guide as of December 2018. I hope to have it completely finished in the near future.

**IMPORTANT NOTE 3**: Please don't skip right to whichever chapter you think will give you code to copy-pasta to write your driver. While Metabase drivers are often fairly small (some as little as 50 lines of code), it takes a lot of careful thought to decide what goes into those 50 lines. Take the time to learn how Metabase drivers work before trying to write one, and writing one will be much easier.

## Table of Contents

This guide is broken out into several chapters, listed below. You should start by reading them in order, and skip over ones that aren't applicable (for example, you can skip the chapter about writing JDBC drivers if your database doesn't support JDBC.)

*  [Chapter 1: The Basics](https://github.com/metabase/metabase/wiki/Writing-a-Driver:-The-Basics)
*  [Chapter 2: Packaging a Driver & Metabase Plugin Basics](https://github.com/metabase/metabase/wiki/Writing-a-Driver:-Packaging-a-Driver-&-Metabase-Plugin-Basics)
*  [Chapter 3: Implementing `metabase.driver` methods](https://github.com/metabase/metabase/wiki/Writing-a-Driver:-Implementing-metabase.driver-methods)
*  [Chapter 4: A Sample Driver](https://github.com/metabase/metabase/wiki/Writing-a-Driver:-A-Sample-Driver)
*  [Chapter 5: Writing Drivers for SQL-Based Databases](https://github.com/metabase/metabase/wiki/Writing-a-Driver:-Writing-Drivers-for-SQL-Based-Databases)
*  [Chapter 6: A Sample SQL Driver](https://github.com/metabase/metabase/wiki/Writing-a-Driver:-A-Sample-SQL-Driver)
*  [Chapter 7: Writing Drivers for SQL-Based Databases that have a JDBC Driver](https://github.com/metabase/metabase/wiki/Writing-a-Driver:-Writing-Drivers-for-SQL-Based-Databases-that-have-a-JDBC-Driver)
*  [Chapter 8: A Sample SQL JDBC Driver](https://github.com/metabase/metabase/wiki/Writing-a-Driver:-A-Sample-SQL-JDBC-Driver)
*  [Chapter 9: Adding Test Extensions, Tests, and Setting up CI](https://github.com/metabase/metabase/wiki/Writing-a-Driver:-Adding-Test-Extensions,-Tests,-and-Setting-up-CI)
*  Chapter 10: Publishing a Driver