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
* import java.sql.*; for regular JDBC programs
* import java.math.*; for Big Decimal and Big Integer support.

**Register JDBC Driver:**
* _Class.forName();_  
Example: Class.forName(“oracle.jdbc.driver.OracleDriver”);
* _DriverManager.registerDriver();_  
Example: DriverManager.registerDriver( mydriver );

**Database URL Formation:**
* _DriverManager.getConnection();_

**Create Connection Object:**
* _DriverManager.getConnection();_
