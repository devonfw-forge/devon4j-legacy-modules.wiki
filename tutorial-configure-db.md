# Tutorial Configure Database

In this tutorial we are going to configure our application to connect with a database. 

## Step 1: Dependencies

First of all we need to keep in mind the technology we are using in our application and what kind of database are we using. The framework has some profiles defined to work with MySQL and h2. So we need to introduce the dependency of the technology that we are using in pom.xml. 

MySQL:

[source]
<dependency>
 	<groupId>mysql</groupId>
 	<artifactId>mysql-connector-java</artifactId>
</dependency>
H2:
<dependency>
<groupId>com.h2database</groupId>
<artifactId>h2</artifactId>
</dependency>

## Step 2: Set the database information

If we are using MySQL or H2 we can just active the profile the framework has configure for us. In src/main/resources/application.properties we need to set the specific profile for our technology.

MySQL:

spring.profiles.active=mysql
H2:
spring.profiles.active=h2mem
Now we need to open the file with name applicarion-mysql.properties, or application-h2mem.properties if we are using H2, and set the information of the our database. We just need to set url, username and password.
MySQL:

# Datasource for accessing the database
spring.jpa.database= mysql
spring.datasource.url= url
spring.datasource.username= username
spring.datasource.password= password
spring.datasource.driver-class-name= com.mysql.jdbc.Driver
spring.jpa.database-platform= org.hibernate.dialect.MySQL5Dialect

H2:
# Datasource for accessing the database
spring.jpa.database=h2
spring.datasource.url= url
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.datasource.username= username
spring.datasource.password= username
spring.datasource.driver-class-name=org.h2.Driver 

[Note] 
If we are using other database technology, we need to create a new profile with the configuration or set the configuration in application.properties and don’t activate any profile.

