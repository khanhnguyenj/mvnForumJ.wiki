### Clone source code
https://github.com/huongdanjavacom/mvnForumJ.git

### Import database
Go to the folder `mvnForumJ/mvnforum/sql` and select the SQL script suitable to the database system you are using.

### Run the application from source code
* Import the repository as Maven project
* Add mvnForumJ/pom.xml and add the JDBC driver for your database, by default, supported PostgreSQL driver.
* Go to `mvnForumJ/mvnforum/src/main/resources` and open `mvn-core.xml`
* Edit database information:
    * driver_class_name
    * database_url
    * database_user
    * database_password
* Run the application with Maven command: `clean package jetty:run`