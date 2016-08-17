[![Regovar datamodel](https://raw.githubusercontent.com/REGOVAR/REGOVAR/master/docs/diagrams/db_schema.png)](https://raw.githubusercontent.com/REGOVAR/REGOVAR/master/docs/diagrams/db_schema.png)

***

* Download [create_all sql](https://github.com/REGOVAR/REGOVAR/blob/master/sandbox/create_all.sql)
* Download [drop_all sql](https://github.com/REGOVAR/REGOVAR/blob/master/sandbox/drop_all.sql)

***

## Tables descriptions



### user
_Store information related to Regovar's users._

| Field              | Type         | Description                                                      |
| :----------------- | :----------- | :--------------------------------------------------------------- |
| **id**             | serial       | [PK] unique id of the user                                       |
| email              | varchar(255) | email of the user                                                |
| password           | varchar(255) | SHA-2 token of the user's password                               |
| firstname          | varchar(255) | the firstname of the user                                        |
| astname            | varchar(255) | the lastname of the user                                         |
| location           | varchar(255) | the location where is working the user (CHU + City by example)   |
| function           | varchar(50)  | the job of the user or the service where he is working           |
| last_activity_date | datetime     | the last date when the user used one of the regovar applications |
| settings           | text         | the settings of the applications are saved online to alow user to retrieve it even if he have to use the application on another computer, or need to reinstall the application   |


### project
_A Regovar project; is like a folder on the OS. it's just here to organise and group analises and samples._

| Field              | Type         | Description                                                      |
| :----------------- | :----------- | :--------------------------------------------------------------- |
| **id**             | serial       | [PK] unique id of the project                                    |
| parent_id          | int          | [FK] can refer to another project id, the parent folder          |
| name               | varchar(50)  | the name of the project; (owner_id, name) shall be unique        |
| comments           | text         | some comments can be stored by project                           |
| data               | text         | JSON data that wrap several statistics/status about the content of this project |

Data in data dictionary :
* number of analyses
* number of samples
* space occupied in database / hard drive disk




### analysis
_many differents analyses can be conducted on the dataset of the project_

| Field              | Type         | Description                                                      |
| :----------------- | :----------- | :--------------------------------------------------------------- |
| **id**             | serial       | [PK] unique id of the analysis                                   |
| name               | varchar(50)  | the name of the analysis                                         |
| project_id         | int          | [FK] the id of the project that own te analysis                  |
| owner_id           | integer      | [FK] the id of the user who created this project                 |
| comments           | text         | some comments can be stored about the analysis                   |
| template_id        | int          | the id of the template (pipe) on which this analysis is based    |
| template_settings  | text         | some custom parameters can be set for the analysis               |
| creation_date      | datetime     | the date when the analysis have been created                     |
| update_date        | datetime     | the last date when the analysis have been edited                 |
| is_archived        | bool         | if the analysis is archived or not; see [archiving analysis]() feature |
| status             | enum         | current status of the analysis : init, in progress, done         |



### selection
_A selection is a subset of variant obtained by applying filters_

| Field              | Type         | Description                                                      |
| :----------------- | :----------- | :--------------------------------------------------------------- |
| **id**             | serial       | [PK] unique id of the user                                       |
| analysis_id        | int          | [FK] the id of the analysis                                      |
| name               | varchar(50)  | the displayed name of the selection                              |
| comments           | text         | some comments can be stored about the selection                  |
| order              | int          | selection are displayed in an ordered list that the user can arrange as he want|
| query              | text         | the JSON description of the query use to retrieve data of this selection|




***

### file

### subject

### subject_relation

### sample

### sample_variant

### parameter
_Store common config / parameters_

| Field              | Type         | Description                                                      |
| :----------------- | :----------- | :--------------------------------------------------------------- |
| **key**            | varchar(50)  | [PK] unique key that identify the parameter                      |
| value              | varchar(255) | the stored value of the parameter                                |
| description        | varchar(255) | the description of the parameter                                 |

Parameter :
* **DatabaseVersion** : the current version of the database;
* **HeavyClientLastVersion** : the version available (and complient with this version of the database) for the last Regovar heavy client;
* **HeavyClient** : JSON dictionary with all information usefull for the Regovar Launcher to be able to download/update the heavy clients;
* **LastBackupDate** : the date of the last database dump;
* **RegovarDatabaseUUID* : UUID of the Regovar database; will be used for during export/import or synchronization with other databases in order to be able to know from where are comming new data imported into the database