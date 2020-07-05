1.- Create a user for access to the console, go to the wildfly home Run the bar %WILDFLY_HOME%\bin\add-user.bat and follow the instructions<br/>
2.- Configure the mysql JDBC<br/>
3.- Download the mysql driver: https://dev.mysql.com/get/Downloads/Connector-J/mysql-connector-java-8.0.17.tar.gz <br/>
4.- We must create a packege folder 'mysql/main' in the path %WILDFLY_HOME%\modules\system\layers\base\com<br/>
5.- Extract the *.tar.gz file<br/>
6.- Put the jar mysql-connector-java-8.0.17.jar inside the folder created<br/>
7.- Create a file with the following name: module.xml<br/>
8.- Put the following code inside the module.xml<br/>
`<module xmlns="urn:jboss:module:1.5" name="com.mysql"><br/>
    <resources>
        <resource-root path="mysql-connector-java-8.0.17.jar" />
    </resources>
    <dependencies>
        <module name="javax.api"/>
        <module name="javax.transaction.api"/>
    </dependencies>
</module>`

9.- Add the driver of mysql in the `standalone.xml` path  %WILDFLY_HOME%\standalone\configuration

`                <drivers>
                    <driver name="h2" module="com.h2database.h2">
                        <xa-datasource-class>org.h2.jdbcx.JdbcDataSource</xa-datasource-class>
                    </driver>
                    <driver name="mysql" module="com.mysql">
                        <driver-class>com.mysql.cj.jdbc.Driver</driver-class>
                        <xa-datasource-class>com.mysql.cj.jdbc.MysqlXADataSource</xa-datasource-class>
                    </driver>
                </drivers>`

10.- Create the data source in the `standalone.xml` path  %WILDFLY_HOME%\standalone\configuration


`<datasource jndi-name="java:jboss/datasources/stvcDB" pool-name="stvcDB" enabled="true" use-java-context="true" statistics-enabled="${wildfly.datasources.statistics-enabled:${wildfly.statistics-enabled:false}}">
                    <connection-url>jdbc:mysql://localhost:3306/stvc?serverTimezone=UTC</connection-url>
                    <driver>mysql</driver>
                    <security>
                        <user-name>root</user-name>
                        <password>admin</password>
                    </security>
                </datasource>`