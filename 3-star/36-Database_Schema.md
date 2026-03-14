# Challenge 36 Database Schema

Using payload on sqlite3 https://github.com/swisskyrepo/PayloadsAllTheThings/blob/master/SQL%20Injection/SQLite%20Injection.md

Base on previous challenge the search bar is vulnerable to sql injection, and using error message tells this is sqlite database

![Sqlite](../Pic/3-star/36-Sqlite.png)

Use UNION SELECT to add the sql injection query to it, after that use SELECT sql FROM sqlite_schema.

![sqlite_schema](../Pic/3-star/36-schema.png)

But error show that the left and right have to have the same ammount of column, so just add 1, 2, until it successful

![Correct](../Pic/3-star/36-Right_answer.png)

Base on the result there are 9 columns 

![Solve](../Pic/3-star/36-Solve.png)

## Coding challenge

The problem is like any sql injection take the user input as sql query

![Found](../Pic/3-star/36_1-Foundcode.png)

Fix by implementing a prepare Statement like function.

![Fix](../Pic/3-star/36_1-fix.png)
