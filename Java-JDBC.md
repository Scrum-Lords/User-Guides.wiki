# Common Databases used:
* MySQL DB
* PostgreSQL DB
* Oracle DB

# JDBC Driver Types:
* JDBC-ODBC Bridge Driver
* JDBC-Native API
* JDBC-Net pure Java
*100% Pure Java

## Connecting to Database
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

