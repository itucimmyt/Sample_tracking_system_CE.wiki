Welcome to the Sample_tracking_system_CE wiki!
DNA was built by Licensed under the Apache License, Version 2.0 (the "License").  

Copyright 2013 International Maize and Wheat Improvement Center.

# Tools needed
* Git from 2.7.4 to current version
* java 1.7 Oracle
* Maven 3.0.5
* Mysql 5.5 
* Tomcat 7.0.54
* Eclipse Juno

# Basic Settings

The user can felt free to select the Operation system (Windows or linux).

You should follow the steps to run DNA Sample tracking System:  

1.- Install all tools

2.- Cloning the project command line "git clone https://github.com/itucimmyt/Sample_tracking_system_CE.git"

2.1.- Run the following maven command lines in the next order using command line (Located in the project's path in the folder libs):

* mvn install:install-file -Dfile=zcommon-6.5.5.jar -DgroupId=org.zkoss.zk -DartifactId=zcommon -Dversion=6.5.5 -DgeneratePom=true -Dpackaging=jar

* mvn install:install-file -Dfile=zhtml-6.5.5.jar -DgroupId=org.zkoss.zk -DartifactId=zhtml -Dversion=6.5.5 -DgeneratePom=true -Dpackaging=jar

* mvn install:install-file -Dfile=zk-6.5.5.jar -DgroupId=org.zkoss.zk -DartifactId=zk -Dversion=6.5.5 -DgeneratePom=true -Dpackaging=jar

* mvn install:install-file -Dfile=zkplus-6.5.5.jar -DgroupId=org.zkoss.zk -DartifactId=zkplus -Dversion=6.5.5 -DgeneratePom=true -Dpackaging=jar

* mvn install:install-file -Dfile=zul-6.5.5.jar -DgroupId=org.zkoss.zk -DartifactId=zul -Dversion=6.5.5 -DgeneratePom=true -Dpackaging=jar
 
3.- Create user in mysql for application  with the privileges to create, edit and run stored procedures.

4.- Run the following SQL scripts using the user and password that you created in the next order using command line (Located in the project's path in the folder DB):
  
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

6.- Edit the "pathProject/src/main/resources/dataAccess.xml" with your mysql credentials

	<property name="url" value="jdbc:mysql://localhost:3306/sampletrackingTest">
		
	</property>
  	<property name="username" value="User"></property>
        <property name="password" value="Password"></property>

You should modify the properties "username" and "Password". The database schema is assigned by default "sampletrackingTest"  because in the SQL scripts is create that schema. 
 
7.- Edit "pathProject/src/main/resources/config.properties" to setting up the  APP:

* mail.smtp.host = host.org
* mail.smtp.port = 587
* mail.account.manager = email_manager@cgiar.org
* mail.account.password = password
* mail.from.email = email_breeding@cgiar.org
* mail.recipients.emails.maize = email_breeding@cgiar.org;
* mail.recipients.emails.wheat = email_breeding@cgiar.org;
* url.maize.production = http://localhost:8080/dna_sample_trackingm/
* url.wheat.production = http://localhost:8080/dna_sample_trackingw/

8.- In the project path type in a command line "mvn compile"

9.- In the project path type in a command line "$mvn package -DskipTests=true" to generate the WAR file

10.- Go your web browser and type the url: http://localhost:8080/dna_sample_tracking_CE/. Click on the link Login and introduce :

   * user:Administrator
   * password:Admin2012
   
**Note**. If you want to use target deploy in the POM.xml you need to configure your application server with the right credentials. If not, only create WAR file and deploy in your application server. **Maize it is the default Crop in the system**. 



