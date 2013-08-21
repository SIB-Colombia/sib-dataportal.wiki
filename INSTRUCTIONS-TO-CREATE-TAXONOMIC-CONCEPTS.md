## INTRODUCTION

The current indexing system of GBIF doesn´t create automatically required information in the table taxon_concept for consult the taxonomic tree of species together with relevant details. Compiling and running the following scripts will generate the missing information.

*   _**NubCreator.java** /portal-index/src/test/java/launcher.nub/NubCreator.java_ 
*   _**TaxonomyDenormaliser.java** /portal-index/src/test/java/launcher/TaxonomyDenormaliser.java_

The next guide indicates the steps to follow to generate required information for consult species through SIB data portal.

### 1. DOWNLOAD JAVA FILE

The Java application that incorporates the required libraries for execution can be downloading from:

    https://sib-dataportal.googlecode.com/files/portal-index-jar-with-dependencies.zip

### 2. SETTINGS CONNECTION TO DATABASE

To connect to database is necessary unzip the file portal-index-jar-with-dependencies.zip for change the configuration file jdbc.properties that is in the root folder where unzip.

First expand the file with your zip management favorite tool, in UNIX you can execute the command:

    unzip portal-index-jar-with-dependencies.zip -d portal-index    

The expanded content of the file will be unzipped into the folder portal-index, look for the file  jdbc.properties that is in the root.

In this file change the connection network with the correct direction where is the database, user name and connection password.

    database.url=jdbc:mysql://database host: port in numbers /database name
    database.user=user name
    database.password= password

It is important that the jdbc.properties file must be in the same folder where is portal-indexjar-with-dependencies.jar otherwise the application cannot found the parameters for access to database. 

### 3. RUNNING

The class to execute is GenerateRequiredSpeciesData.java that is in the package net.sibcolombia.launcher.

It is necessary that the database and MySql services are active. 
Java command to execute the application:

    java -cp portal-index-jar-with-dependencies.jar net.sibcolombia.launcher.GenerateRequiredSpeciesData

Where portal-index-jar-with-dependencies.jar is the file that contains all the libraries and required classes, net.sibcolombia.launcher is the package that contains the class to execute and GenerateRequiredSpeciesData is the class to process and deposits the taxonomic information in the database.

The application looking for existing resources in the database and complete the information in all of them. When the execution finish you watch a screen message that shows that is over.

It is important to run the script database reprocessing fullProcess.sql found in the db folder of the project portal-web, once finished the execution of this application.