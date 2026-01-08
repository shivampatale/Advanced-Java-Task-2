Java MySQL Connection – Display Students
About
This is a simple Java program that connects to a MySQL database using JDBC and 
displays student records from the students table.
---
Requirements
Java (JDK 8 or above)
MySQL Database
MySQL Connector/J (JDBC Driver)
---
How to Run
1. Create database and table:
Copy code
Sql
CREATE DATABASE testdb;
USE testdb;

CREATE TABLE students (
id INT,
name VARCHAR(50),
age INT
);

2. Add MySQL Connector/J .jar file to the project.

3. Update database credentials in the code:
Java
String user = "root";
String pass = "your_password";

4. Compile and run:

Bash
javac DisplayStudents.java
java DisplayStudents
---
 Output

ID | NAME | AGE
--------------------
1 | Rahul | 20
2 | Anita | 21
.
.
.
---
Conclusion
This project demonstrates basic Java–MySQL connectivity using JDBC and 
fetching data from a database table.