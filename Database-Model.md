![Regovar datamodel](https://raw.githubusercontent.com/REGOVAR/REGOVAR/master/docs/diagrams/db_schema.png)

***

* Download [create_all sql](https://github.com/REGOVAR/REGOVAR/blob/master/sandbox/create_all.sql)
* Download [drop_all sql](https://github.com/REGOVAR/REGOVAR/blob/master/sandbox/drop_all.sql)

***

## Tables descriptions



### user
_Store information related to Regovar's users_

| Field              | Type         | Description |
| :----------------- | :----------- | :---------- |
| id                 | serial       | unique id of the user |
| email              | varchar(255) | email of the user |
| password           | varchar(255) | SHA-2 token of the user's password |
| firstname          | varchar(255) | |
| lastname           | varchar(255) | |
| location           | varchar(255) | |
| function           | varchar(50)  | |
| last_activity_date | datetime     | |


### project


### analyze

### selection

***

### file

### subject

### subject_relation

### sample

### sample_variant

### 