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

2.- Cloning the project command line "git clone https://github.com/itucimmyt/Sample_tracking_system_CE.git"
 
3.- Create user in mysql for application  

4.- Run the following SQL scripts in the next order using command line (Location in the project's path in the folder DB):  
* mysql -u "User" -p"password" < script_create_schema_test.sql
* mysql -u "User" -p"password" < script_insert_test.sql  
* mysql -u "User" -p"password" sampletrackingTest < Insert_sampleID.sql
* mysql -u "User" -p"password" sampletrackingTest < Update_sampleID.sql
* mysql -u "User" -p"password" sampletrackingTest < sp_add_fields_template_result.sql
* mysql -u "User" -p"password" sampletrackingTest < sp_count_params_data.sql
* mysql -u "User" -p"password" sampletrackingTest < sp_delete_fields_template.sql
* mysql -u "User" -p"password" sampletrackingTest < sp_delete_study.sql
* mysql -u "User" -p"password" sampletrackingTest < sp_study_template_add.sql
  
4.- In the project path type in a command line "mvn clean"

5.- In the project path type in a command line "mvn compile"

6.- Edit the dataAccess.xml with your mysql credentials

	<property name="url" value="jdbc:mysql://localhost:3306/sampletrackingTest">
		
	</property>
  	<property name="username" value="User"></property>
        <property name="password" value="Password"></property>

You should modify the properties "username" and "Password". The database schema is assigned by default "sampletrackingTest"  because in the SQL scripts is create that schema. 
 
7.- Edit config.properties to set up email settings   
8.- In the project path type in a command line "mvn compile"
9.- In the project path type in a command line "$mvn package -DskipTests=true" to generate the WAR file
   
**Note**. If you want to use target deploy in the POM.xml you need to configure your application server with the right credentials. If not, only create WAR file and deploy in your application server. **Maize it is the default Crop in the system**. 



