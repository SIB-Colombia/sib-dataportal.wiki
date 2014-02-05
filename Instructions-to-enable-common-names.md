### INTRODUCTION ###

The current indexing system of GBIF doesn´t create automatically required information in the table common_name for the search by common names. Compiling and running the following scripts will generate the missing information.

###FILES###
For this process is necessary the following files:

    - catalogue_of_life_common_name.txt (In this file you can find the common names in spanish and english).
    - common_name.txt (In this file you can find common names in spanish)
    - create_tables.sql
    - generate_common_names.sql
    - extract_data.sql
    - create records.sql
    - index taxon_concept.sql
    - is_nub_concept.sql

You can download those files in [https://code.google.com/p/sib-dataportal/downloads/detail?name=common_names.zip](https://code.google.com/p/sib-dataportal/downloads/detail?name=common_names.zip). 

If you need common names in others language, first you need to install the catalogue of life database and then you must modify the file **extract_data.sql** to extract the desired common names.

###RUNNING###
Run the following files:

    - create_records.sql 
    - index_taxon_concept.sql.

Call the procedure index_taxon_concept() with the instruction 

    call index_taxon_concept();

Run the following file: 

    is_nub_concept.sql

You need to put the file **catalogue_of_life_common_name.txt**, **language.txt** and **common_name.txt** in the folder **C:/Temp** or change in **create_tables.sql** file the path.

Create and load data in a temporal tables, for that run the next script 

    create_tables.sql

Now you need to run the script **generate_common_names.sql**, which create a procedure that create all the 
information in the table **common_name**.

Call the procedure with the following instruction:

    call generate_common_names();
