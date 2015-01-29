Now that the GBIF Registry has been shut down there are some problems. We got the [issue 134](https://github.com/SIB-Colombia/sib-dataportal/issues/134). Here you'lle find some tips to assist in handling the data integrity problems.

So after adding the "new biodatasource" manually in the HIT, updating the metadata and synchronizing the data, please do the following modifications in the table _data_resource_ and _data_provider_.

**NOTE: Please backup database and do this steps before running any indexation script**

***




## Automatic method

Just run [https://github.com/SIB-Colombia/sib-dataportal/blob/master/portal-web/db/util/data_resource_duplicates.sql](https://github.com/SIB-Colombia/sib-dataportal/blob/master/portal-web/db/util/data_resource_duplicates.sql)

## Manual method

Please follow the next steps according to the case:

### CASE 1: When there is new resource of new publisher 

Here is where there are less problems, since the new entry of the resource and the publisher  will be required. Just try to keep this first entry as the main entry when the data of the publisher and the provider, since they starts to duplicate in the cases 2 y 3.

#### Updating publisher

The following query will bring the list of publishers, so can know the id of the new publisher:

    select id, name, deleted from data_provider;

Example:

| id | name                                                                           | deleted             |
|----|--------------------------------------------------------------------------------|---------------------|
|  1 | GBIF Data portal                                                               | NULL                |
|  2 | Instituto Humboldt                                                         | NULL                |
|  **3** | **CIAT**         | **NULL**              |


**Adding GBIF UUID to publisher**

Get the publisher UUID from the GBIF portal and update it

Example:

Get UUID from CIAT in the URL http://www.gbif.org/publisher/fee3882f-5360-4f01-a1ca-767c48fa629c

    update data_provider set uuid="fee3882f-5360-4f01-a1ca-767c48fa629c" where id=3;

**Adding logo to publisher**

Example

    update data_provider set logo_url="https://s3.amazonaws.com/IPT/dataportal/logos/ciat.png" where id=3;

#### Updating resource

The following query will bring the list of publishers, so can know the id of the new resource:

    select id, name, data_provider_id,  deleted from data_resource;

Example:

| id | name                                                                                                                                                                                           | data_provider_id | deleted             |
|----|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------|---------------------|
|  1 | GBIF Data portal Derived Taxonomy                                                                                                                                                              |                1 | NULL                |
|  2 | Colección Herbario Federico Medem Bogotá - FMB                                                                                                                                                 |                2 | NULL                |
|  3 | Coleccion de sonidos ambientales                                                                                                                                                               |                2 | NULL                |
|  **4** |  **A geographic distribution database of Mononychellus mites**                                                                                                                           |                **3** | **NULL**                |



**Adding GBIF UUID to resource**

Get the resource UUID from the GBIF portal and update it

Example:

Get UUID from this resource in the URL  http://www.gbif.org/publisher/fee3882f-5360-4f01-a1ca-767c48fa629c

    update data_resource set gbif_registry_uuid="fee3882f-5360-4f01-a1ca-767c48fa629c" where id=4;


**Adding logo to resource**

     update data_resource set logo_url="https://s3.amazonaws.com/IPT/dataportal/logos/ciat.png" where id=3;


### CASE 2: When there is a new resource of an existing publisher

Here, the registry of the publisher will be duplicated in the _data_provider_ table.

#### Manually
The following changes must be done:

**Looking for duplicated publisher**

Using the following query the duplicated record of the publisher can be noticed

     select id, name, deleted from data_provider;

Example:

| id | name                                                                           | deleted             |
|----|--------------------------------------------------------------------------------|---------------------|
|  1 | GBIF Data portal                                                               | NULL                |
|  2 | Instituto Humboldt                                                         | NULL                |
|  **3** | **CIAT**         | **NULL**              |
|  4 | Universidad del Valle                                                         | NULL                |
|  5 | Universidad de Antioquía                                                      | NULL                |
|  **6** | **CIAT**         | **NULL**              |

In this example the publisher with _id=6_ is duplicated with the _id=3_


Using the following query the misplaced _data_provider_id_ of the resource can be noticed

     select id, name, data_provider_id, deleted from data_resource;

Example:

| id | name                                                                                                                                                                                           | data_provider_id | deleted             |
|----|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------|---------------------|
|  1 | GBIF Data portal Derived Taxonomy                                                                                                                                                              |                1 | NULL                |
|  2 | Colección Herbario Federico Medem Bogotá - FMB                                                                                                                                                 |                2 | NULL                |
|  3 | Coleccion de sonidos ambientales                                                                                                                                                               |                2 | NULL                |
|  **4** |  **A geographic distribution database of Mononychellus mites**                                                                                                                           |                **3** | **NULL**                |
|   |  (several other resources)                                                                                                                          |                |               |
|  **10** |  **A geographic distribution database of Cajanus**                                                                                                                           |                **6** | **NULL**                |


Resource with _id=10_ should be referencing the _data_provider_id=3_ instead of _data_provider_id=6_


**Replacing id of publisher in _data_resource_**

Example:

    update data_resource set data_provider_id=3 where data_provider_id=6;

**Replacing id of publisher in the occurrence record tables**

Example:

    update occurrence_record set data_provider_id=3 where data_provider_id=6;
    update raw_occurrence_record set data_provider_id=3 where data_provider_id=6;

**Mark the duplicated publisher as deleted**

Example:

    update data_provider set deleted=now() where id =6;

| id | name                                                                           | deleted             |
|----|--------------------------------------------------------------------------------|---------------------|
|  1 | GBIF Data portal                                                               | NULL                |
|  2 | Instituto Humboldt                                                         | NULL                |
|  3 | CIAT         | NULL              |
|  4 | Universidad del Valle                                                         | NULL                |
|  5 | Universidad de Antioquía                                                      | NULL                |
|  **6** | **CIAT**         | **2014-04-01 19:46:26**              |

#### Automatic
Please check [https://github.com/SIB-Colombia/sib-dataportal/blob/master/portal-web/db/util/data_provider_duplicates.sql](https://github.com/SIB-Colombia/sib-dataportal/blob/master/portal-web/db/util/data_provider_duplicates.sql)

Then do the same steps of CASE 1



### CASE 3: When there is an update of an existing resource

In this case, a duplicated record of the resource will appear in _data_resource_ table
### Manually
Using the following query the duplicated resource can be noticed

     select id, name, data_provider_id, deleted from data_resource;

Example:

| id | name                                                                                                                                                                                           | data_provider_id | deleted             |
|----|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------|---------------------|
|  1 | GBIF Data portal Derived Taxonomy                                                                                                                                                              |                1 | NULL                |
|  2 | Colección Herbario Federico Medem Bogotá - FMB                                                                                                                                                 |                2 | NULL                |
|  3 | Coleccion de sonidos ambientales                                                                                                                                                               |                2 | NULL                |
|  **4** |  **A geographic distribution database of Mononychellus mites**                                                                                                                           |                **3** | **NULL**                |
|   |  (several other resources)                                                                                                                          |                |               |
|  10 |  A geographic distribution database of Cajanus                                                                                                                           |                3 | NULL                |
|  **11** |  **A geographic distribution database of Mononychellus mites**                                                                                                                           |                **7** | **NULL**                |

So, the old registry is the _id=4_ new registry is the _id=11_

**Mark all the occurrence records of the old registry as deleted**

Example:

    update occurrence_record set deleted=now() where data_resource_id=4;
    update raw_occurrence_record set deleted=now() where data_resource_id=4;

**Update new records with old registry data**

Example:

    update occurrence_record set data_resource_id=4 where data_resource_id=11;
    update raw_occurrence_record set data_resource_id=4 where data_resource_id=11;

**Mark new resource registry as deleted**

Example:

    update data_resource set deleted=now() where id =11;

| id | name                                                                                                                                                                                           | data_provider_id | deleted             |
|----|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------|---------------------|
|  1 | GBIF Data portal Derived Taxonomy                                                                                                                                                              |                1 | NULL                |
|  2 | Colección Herbario Federico Medem Bogotá - FMB                                                                                                                                                 |                2 | NULL                |
|  3 | Coleccion de sonidos ambientales                                                                                                                                                               |                2 | NULL                |
|  4 |  A geographic distribution database of Mononychellus mites                                                                                                                           |                3 | NULL                |
|   |  (several other resources)                                                                                                                          |                |               |
|  10 |  A geographic distribution database of Cajanus                                                                                                                           |                3 | NULL                |
|  **11** |  **A geographic distribution database of Mononychellus mites**                                                                                                                           |                **7** | **2014-04-01 18:46:26**                |


Then do the steps of CASE 2 and after that the steps of CASE 1.