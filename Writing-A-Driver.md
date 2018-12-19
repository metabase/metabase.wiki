So here's the scenario: you love Metabase. It's changed your life. But you have some data in Visual Fox Pro '98 database and you need to make charts with it, and it might be a while before the core Metabase team writes a driver for you. No problem! Writing one yourself is easy, and might even be fun, as this guide will hopefully show you.

**IMPORTANT NOTE**: Metabase driver architecture has changed significantly for the 0.32 release as part of a [project to make it truly possible to ship 3rd party drivers as separate plugins](https://github.com/metabase/metabase/pull/9087). Make sure you're developing your driver against 0.32.0 or above to ensure future compatibility. (At the time of this writing, December 2018, 0.32 hasn't shipped yet, so you should develop against `master`.)

## Table of Contents

This guide is broken out into several chapters, listed below. You should start by reading them in order, and skip over ones that aren't applicable (for example, you can skip the chapter about writing JDBC drivers if your database doesn't support JDBC.)

*  [Chapter 1: The Basics](https://github.com/metabase/metabase/wiki/Writing-a-Driver-Chapter-1:-The-Basics)
*  [Chapter 2: Packaging a Driver & Metabase Plugin Basics](https://github.com/metabase/metabase/wiki/Writing-a-Driver-Chapter-2:-Packaging-a-Driver-&-Metabase-Plugin-Basics)
*  [Chapter 3: A Sample Driver](https://github.com/metabase/metabase/wiki/Writing-a-Driver-Chapter-3:-A-Sample-Driver)
*  Chapter 4: Writing Drivers for SQL-Based Databases
*  Chapter 5: A Sample SQL Driver
*  Chapter 6: Writing Drivers for SQL-Based Databases that have a JDBC Driver
*  Chapter 7: A Sample SQL JDBC Driver
*  Chapter 8: Adding Test Extensions
*  Chapter 9: Submitting a PR