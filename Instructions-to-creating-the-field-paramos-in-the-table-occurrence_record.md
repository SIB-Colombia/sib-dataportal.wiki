## INTRODUCTION ##

Before start this process is necessary run the following sentence:

    alter table occurrence_record add paramo varchar(255);

and the **table_paramo.sql** file that is in the root of SHPParamos.zip.

The current indexing system of GBIF doesn´t create automatically required information in the table occurrence_record for consult the 'paramos'. Compiling and running the following scripts will generate the missing information.

    Client /SHPParamos/src/client/Client

### 1. DOWNLOAD .ZIP FILE ###

The .zip file with the Java application that incorporates the required libraries for execution , the two configuration files and the Paramos shapefile can be downloading from:

[https://s3.amazonaws.com/IPT/dataportal/tools/SHPParamos.zip](https://s3.amazonaws.com/IPT/dataportal/tools/SHPParamos.zip)

### 2. SETTINGS CONNECTION TO DATABASE ###

To connect to database is necessary unzip the file SHPParamos.zip for change the configuration file server_config.xml that is in the root folder where unzip.

First expand the file with your zip management favorite tool, in UNIX you can execute the command:

    unzip SHPParamos.zip -d SHPParamos

Look for the file server_config.xml that is in the root.

In this file change the connection network with the correct direction where is the database, database name,  user name and connection password.

    <database name="portal" ip_addr="localhost" port="3306">
    <user name="server">root
    <password user="server">password

It is important that the server_config.xml file must be in the same folder where is SHPParamos.jar otherwise the application cannot found the parameters for access to database.


### 3. SHAPE FILE ###

To use the shape file is necessary unzip the file SHPParamos.zip for change the configuration file client_config.xml that is in the root folder where unzip.

First expand the file with your zip management favorite tool, in UNIX you can execute the command:

    unzip SHPParamos.zip -d SHPParamos

Look for the file client_config.xml that is in the root.

In this file change the path of the file.

    <shape path="C://Users//PC 2//Desktop//Paramos_2012//Paramos_100K_2012_wgs84.shp">

It is important that the client_config.xml file must be in the same folder where is SHPParamos.jar otherwise the application cannot found the parameters for access to database. 

### 4. RUNNING ###

It is necessary that the database and MySql services are active. 

Java command to execute the application:

    java -jar SHPParamos.jar


Where SHPParamos.jar is the file that contains all the libraries and required classes.

The application looking for existing resources in the database and complete the information in all of them. When the execution finish you watch a screen message that shows that is over.