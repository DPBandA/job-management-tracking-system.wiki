# Install MySQL JDBC Driver on Wildfly
See this article for details: [Install and Configure MySQL JDBC Driver on JBoss Wildfly](https://medium.com/@hasnat.saeed/install-and-configure-mysql-jdbc-driver-on-jboss-wildfly-e751a3be60d3)
# JDBC Connection Pool
This section explains how to configure a JDBC connection pool in the Glassfish/Payara application server.
## MySQL JDBC Connection Pool
The MySQL 8 driver requires the JDBC connection pool properties to be set as shown in the image below:

![JDBC Connection Pool Properties](https://github.com/DPBandA/system-management/blob/master/doc/images/glassfish/JDBC%20Connection%20Pool%20Properties.png?raw=true)

**NB**: For the Datasource Classname use com.mysql.cj.jdbc.MysqlDataSource.

## MS SQL Server Connection Pool

The application may need to connect an MS Server connection pool. A sample connection configuration is given below.

**General Properties**<br/>
Pool Name: ACCPACDBPool<br/>
Resource Type: java.sql.Driver<br/>
Driver Classname: net.sourceforge.jtds.jdbc.Driver<br/><br/>
**Additional Properties**<br/>
URL: jdbc:jtds:sqlserver://finance/bsjdat/dbo<br/>
user: jmts<br/>
password: password<br/>

NB: The jtds-1.2.5.jar library is needed in the glassfish lib folder.

# Glassfish/Payara Application Server Configuration
The following procedure assumes that the default 'domain1' domain is being used.

After intalling the application server change the admin user password by issuing the following command in the "bin" directory of the application server installation `asadmin change-admin-password`

Optionally, change the port on which the server runs from 8080 to 80 in the  '[application server installation]\glassfish\domains\domain1\config\domain.xml' configuration file.

Start the server with `asadmin start-domain`. Stop the server with `asadmin stop-domain`.

Install the server as a service by running the command `asadmin create-service --name name_of_service`

Access the admin console of the application server at http://localhost:4848 then under Configurations --> server-config --> Virtual Servers --> server, add a system property for the 404 error page as follows: 

`name = send-error_1, value = code=404 path=${com.sun.aas.instanceRoot}/docroot/404.html reason=Resource_not_found`

## Fine Tuning Payara Server 5
See this [blob post](https://blog.payara.fish/fine-tuning-payara-server-5-in-production) for details. 

As a minimum, the following should be added to the domain.xml file:
`<jvm-options>-Xmx6114m</jvm-options>
        <jvm-options>-Xms6114m</jvm-options>
        <jvm-options>-XX:MetaspaceSize=256m</jvm-options>
        <jvm-options>-XX:MaxMetaspaceSize=2g</jvm-options>
        <jvm-options>-Dfish.payara.classloading.delegate=false</jvm-options>
        <jvm-options>-XX:+UseG1GC</jvm-options>
        <jvm-options>-XX:+UseStringDeduplication</jvm-options>
        <jvm-options>-XX:+DisableExplicitGC</jvm-options>`.

Remove the default `<jvm-options>-Xmx512m</jvm-options>`first.

Set Maximum Pool Size = 320.

Set Max Wait Time = 5000.

## Fine Tuning Glassfish 3

Set the Xms/x memory option to 6G (6144M).

Set Maximum Pool Size = 320.

Set Max Wait Time = 5000.
