# Previous settings

 Run the following maven command line (Located in the project's path in the folder libs):

* mvn install:install-file -Dfile=lib/BrAPI-1.0.0.jar -DgroupId=org.wso2 -DartifactId=BrAPI -Dversion=1.0.0 -Dpackaging=jar

The database from DNA project has been modified in the structure and it has more dataset examples for catalogs. 

We suggest to Drop the Schema and run again all scripts to have a new schema clean with more data in the catalogs.

# Feature list from Release 1.5.3.
## Functional features

* Avoiding duplicate random controls.
* Adding new columns to Intertek report.
* Setting labels in blank in empty wells.
* Creating rule to avoid duplicity in the researcher initials.
* Adding ZZ-blank to all different controls and adding query module to filter plate in order ascendant. for Intertek report.
* Study edition  number of plates have been fixed.
* Creating JUnit tests for BrAPI.
* Updated  setting for email management.
* Modifying shipping order query. Ascendant sample detail.
* Updated params for dataAccessTest.xml.
* Sheet details for intertek report  have been updated. 

## Not functional features
* Integrating with standard BrAPI.
* Test scripts SQL have been fixed.
* Test has been created for program business.
* Integrating DNA project with a server for integration continuous (TFS).
* Creating generic project name (WAR).
* Integrating DB scripts to CE project.

