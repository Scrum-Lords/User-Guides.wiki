# Java JDBC:
Java JDBC is a Java API that is able to access different kinds of tubular data, especial data stored in relational databases. The JDBC is a independent connection between the java language and a wide range of databases.

***

# Common Databases used:
* MySQL DB
* PostgreSQL DB
* Oracle DB

# JDBC Driver Types:
* JDBC-ODBC Bridge Driver
* JDBC-Native API
* JDBC-Net pure Java
* 100% Pure Java

# Connecting to Database
**Import JDBC Packages:**
* _import java.sql.*;_ for regular JDBC programs
* _import java.math.*;_ for Big Decimal and Big Integer support.

**Register JDBC Driver:**
* _Class.forName();_  
Example: Class.forName(“oracle.jdbc.driver.OracleDriver”);
* _DriverManager.registerDriver();_  
Example: DriverManager.registerDriver( mydriver );

**Database URL Formation:**
* _DriverManager.getConnection();_

**Create Connection Object:**
* _DriverManager.getConnection();_

**Interfaces:**
* Statements (used for general-purpose access to database, useful when using g static SQL statements at runtime but interface cannot accept parameters)
* PreparedStatment (useful when using SQL statements multiple times and can accept interface input parameters at runtime)
* CallableStatments (use when accessing database stored procedures and is able to accept runtime input parameters)

#Type of ResultSet
* _ResultSet.Type_FORWARD_ONLY_ (The cursor can only move forward in the result set)
* _ResultSet.TYPE_SCROLL_INSENSITIVE_ (the cursor can move both forward and backward, and the result set is not sensitive to changes made by others to the database that occurred after result set is created)
* _ResultSet.TYPE_scroll_SENSITIVE_ (he cursor can move both forward and backward, and the result set is sensitive to changes made by others to the database that occurred after result set is created)

## Concurrency of ResultSet
*_ResultSet.CONCUR_READ_ONLY_ (Creates a read-only result set. This is default)
*_ResultSet.CONCUR_UPDATABLE_ (Creates a updateable result set)

