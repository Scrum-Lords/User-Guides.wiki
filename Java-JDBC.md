# Important Database Commands 
# Common Databases
* MySQL DB
* PostgreSQL DB
* Oracle DB

# JDBC Driver Types
* JDBC-ODBC Bridge Driver
* JDBC-Native API
* JDBC-Net pure Java
*100% Pure Java

## Connecting to Database
**Import JDBC Packages:**
* import java.sql.*; for regular JDBC programs
* import java.math.*; for Big Decimal and Big Integer support.

**Register JDBC Driver:**
* _Class.forName();_ Example: Class.forName(“oracle.jdbc.driver.OracleDriver”);
* DriverManager.registerDriver(); Example: DriverManager.registerDriver( mydriver );

**Database URL Formation:**
* DriverManager.getConnection();

**Create Connection Object:**
* DriverManager.getConnection();
