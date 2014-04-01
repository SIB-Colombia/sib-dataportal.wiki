
Now that GBIF Registry is shouted down there is problems we got the [issue 134](https://github.com/SIB-Colombia/sib-dataportal/issues/134). Here there are some help how to handle the data integrity problems


### When there is a new resource of an existing publisher

#### Replacing id of publisher in _data_resource_


| id | name                                                                           | deleted             |
|----|--------------------------------------------------------------------------------|---------------------|
|  1 | GBIF Data portal                                                               | NULL                |
|  2 | Universidad del Valle                                                          | NULL                |
|  3 | Instituto de Investigación de Recursos Biológicos Alexander von Humboldt       | NULL                |
|  4 | Federación Nacional de Cafeteros de Colombia                                   | NULL                |
|  5 | Fundación Pro-Sierra Nevada de Santa Marta                                     | NULL                |
|  6 | Universidad del Valle                                                          | NULL                |




#### Replacing id of publisher and resource 

#### Adding GBIF UUID to resource

#### Mark duplicated publisher as deleted 

    update data_provider set deleted=now() where id =46;


### When there is a new resource of a new publisher



#### Adding GBIF UUID and logo to publisher



