1.- Create a user for access to the console, go to the wildfly home Run the bar %WILDFLY_HOME%\bin\add-user.bat and follow the instructions<br/>
2.- Configure the mysql JDBC<br/>
3.- Download the mysql driver: https://dev.mysql.com/get/Downloads/Connector-J/mysql-connector-java-8.0.17.tar.gz <br/>
4.- We must create a packege folder 'mysql/main' in the path %WILDFLY_HOME%\modules\system\layers\base\com<br/>
5.- Extract the *.tar.gz file<br/>
6.- Put the jar mysql-connector-java-8.0.17.jar inside the folder created<br/>