You need the following files:
* distribution.txt
* families.txt
* publication.txt
* taxonomy.txt
* vernacular.txt

If you don´t have the files or you want a new version of them, please run the next script in Catalog of Life database.
**creating_files.sql**

Now you need to put the files in the folder **C:/Temp** or change in **import_data.sql** file the path.

The next step is create and load data in a temporal tables, for that run the next script
**import_data.sql**

You need to check if the distribution table is in your database, if doesn´t exist please run the next script to create this one
**distribution.sql**

It must make the following changes:

    alter table common_name MODIFY iso_language_code char(3);
    alter table common_name alter iso_language_code set default 'spa';
    alter table remote_concept alter id_type set default 0;
    delete from col_taxa where rank in ('form', 'subspecies','variety');

Now you need to run the next script, which create all the information in the tables taxon_concept, taxon_name, remote_concept and common_name
**index.sql**

It must run the next script
**updates.sql**

And finally it must update is_nub_concept value in the taxon_concept table for the new records
**update portal.taxon_concept as tc, portal.common_name set is_nub_concept = 1 where tc.id = taxon_concept_id;**