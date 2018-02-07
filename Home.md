Welcome to the Sample_tracking_system_CE wiki!
DNA was built by Licensed under the Apache License, Version 2.0 (the "License").  

Copyright 2013 International Maize and Wheat Improvement Center.

# Tools needed
* Git
* java 1.7 Oracle
* Maven 3.0.5
* Mysql 5.5 
* Tomcat 7.0.54, JBoss, WAS, BEA
* Eclipse Juno

# Basic Settings

You should follow the steps to run DNA Sample tracking System:  

1.- Install all tools
2.- Cloning the project  
2.- Create user in mysql for application  
3.- Run the following SQL scripts in the next order:  
* sample_web_ce.sql  
* sample_web_data.sql  
* deleteStudy.sql  

4.- Clone project  
5.- Edit the dataAccess.xml with your credentials  
6.- Edit config.properties to set up email  
7.- Compile the project  
8.- If you want to use target deploy in the POM.xml you need to configure your application server with the right credentials. If not, only create WAR file and deploy in your application server.  



