# Prerequisites
-Install a MySQL server

-[MySQL .NET Connector](http://dev.mysql.com/downloads/connector/net/)

# Downloading database dump
-[Official Apocrypha SQL Dump](http://eve.no-ip.de/apo15/apo15-mysql5-v1.sql.bz2)

# Installing database
Once you have all the required programs, dlls and sql data we can start importing the SQL files into the MySQL server.

### 1. Connect to your database
Open your preferred database client, in this tutorial we will be using MySQL official command line tool

### 2. Create a new database
`create database evesharp;`

### 3. Mark it as active
`use evesharp;`

### 4. Start importing Apocrypha database dump
`source C:\sql\apo15-mysql5-v1.sql;`
(make sure the path is correct, if not just change it)

### 5. Generate update SQL files
EVESharp comes with some database patches (new tables and such stuff) and those are needed for the server to work. To generate those files you should run these two .bat (or .sh files if you are setting up the database server under linux) files:
Server/Updates/Utils/Merge-Oficial.bat
Server/Updates/Utils/Merge-Server.bat

### 6. Import database changes
Once the Apocrypha sql file finishes importing you must start importing the rest of SQL files under Server/Updates. But, hold on! do not import just 'em all, do it by this order:
`source C:\dev\evesharp\Server\Updates\Oficial.sql;`
`source C:\dev\evesharp\Server\Updates\Static.sql;`
`source C:\dev\evesharp\Server\Updates\Dynamic.sql;`
`source C:\dev\evesharp\Server\Updates\Server.sql;`
`source C:\dev\evesharp\Server\Updates\Prime.sql;`

## Congrats, you've just created the necessary database for EVESharp