# Development environment

## Running server using maven
It is possible to start WEB server using maven. It is also possible to run it in this way in Jetty as well as in Tomcat. This means that for running the application you can use one of the following commands: 'mvn jetty:run' or 'mvn tomcat7:run'.

Both servers will allow you to connect via HTTP as well as HTTPS, where URL ot the application is [http://localhost:8080/](http://localhost:8080/) resp. [https://localhost:8443/](https://localhost:8443/)

Certificate used for HTTPS is saved in keystore: src/test/config/keystore. Password to the keystore is 'csldcsld'.

Both servers also makes accessible external resources using JNDI. At the moment it is database and email. It is possible to find configuration in `src/test/config/jetty.xml` resp. `src/test/config/tomcat.xml`

## Database
Setting suppose that developer will set up database serevr PostgreSQL version 9 or higher. This server then will have database 'csld', with user 'csld' having rights towards this database and with password 'csld'.

It is possible to create this database using script `sql/prepareDb.sh` resp. `sql/prepareDb.bat`. This script drops old database CSLD if it exists and create new one. Then all patches to the database are applied using Flyway as part of starting the application. 

JDBC URL databáze is jdbc:postgresql://localhost/csld

If you don't like these settings, it is possible to give parameters of connection from command line `mvn jetty:run -Ddb.url=URL -Ddb.username=Username -Ddb.password=Password` it is not possible for tomcat at the moment. 

## Mailserver
For testing environment we only store emails into the files. Files are in EML format, with which can work any standard mail client and they are stored in csld directory of tmp of your system. Additionaly is the content redirected to standard output. 