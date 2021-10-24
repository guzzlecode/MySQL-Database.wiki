# Hi, Coders!
In this section, we will learn a basic SQL Query, namely Create Database, where we will create a database into our DBMS, the following is an explanation

# Query #1 : Create Database Syntax
![Query #1](https://github.com/guzzlecode/MySQL-Database/blob/master/Presentation%20Query%20SQL/Query%20%231.PNG)

In this section, the following Query snippets can be applied

```.sql
CREATE DATABASE db_campus;
```

Here's an example of its application

![Execute Query #1](https://github.com/guzzlecode/MySQL-Database/blob/master/Execute%20Query/Execute%20Query%20%231.gif)

Well Done. What next

#  Query #2 : Checking Database if Exist

If you have created it, check whether the database exists or not on the MySQL DBMS server, With a query like the following

![Check Database](https://github.com/guzzlecode/MySQL-Database/blob/master/Presentation%20Query%20SQL/Query%20%232.PNG)

In this section, the following Query snippets can be applied

```.sql
SHOW DATABASES;
```

Here's the result of the execution

![Check Database](https://github.com/guzzlecode/MySQL-Database/blob/master/Execute%20Query/Checking%20Database.gif)

#  Query #3 : Access & Using the Database

If we have found the database is already available in the MySQL DBMS, we can simply use the USE query to access the database and manage the data in it

![Access Database](https://github.com/guzzlecode/MySQL-Database/blob/master/Presentation%20Query%20SQL/Query%20%233.PNG)

In this section, the following Query snippets can be applied

```.sql
USE db_campus;
```

Here's the result of the execution

![Using Database](https://github.com/guzzlecode/MySQL-Database/blob/master/Execute%20Query/Using%20Database.gif)

Notes: <br/>
**If you have successfully accessed the database, make sure you don't access another database, because it will potentially make mistakes when managing the data in it, either when creating tables, but the table is not in the database in question, it happens very often, so make sure you have accessed the database. What is meant is**