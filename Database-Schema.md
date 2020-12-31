![](https://app.quickdatabasediagrams.com/#/d/QWG25q)


| 📋        | `Users`                         | Data Type            |
| --------- | ------------------------------- | -------------------- |
| **PK**    | **id**                          | **serial**           |
|           | username                        | varchar(20), unique, not null  |
|           | email                           | varchar(50), unique, not null |
|           | firstName                       | varchar(50)          |
|           | lastName                        | varchar(50)          |
|           | passwordHash                    | varchar(255)         |
|           | created_at                      | timestampz           |
|           | updated_at                      | timestampz           |

| 📋        | `Reviews`                       | Data Type             |
| --------- | ------------------------------- | --------------------  |
| **PK**    | **id**                          | **serial**            |
| **FK**    | spotId                          | integer, not null     |
| **FK**    | userId                          | integer, not null     |
|           | stars                           | integer MAX(5)        | 
|           | title                           | varchar(50)           | 
|           | body                            | text                  | 
|           | created_at                      | timestampz            |
|           | updated_at                      | timestampz            |


| 📋        | `Spots`                         | Data Type             |
| --------- | ------------------------------- | --------------------  |
| **PK**    | **id**                          | **serial**            |
|           | name                            | varchar(50), not null | 
|           | description                     | text                  |
|           | img_url                         | string                |
|           | type                            | varchar(50), not null |
|           | created_at                      | timestampz            |
|           | updated_at                      | timestampz            | 



| 📋        | `SpotCollections` (Join)        | Data Type             |
| --------- | ------------------------------- | --------------------  |
| **PK**    | **id**                          | **serial**            |
| **FK**    | collectionId                    | integer, not null     |
| **FK**    | spotId                          | integer, not null     |
|           | created_at                      | timestampz            |
|           | updated_at                      | timestampz            |


| 📋        | `Collections`                   | Data Type        |
| --------- | ------------------------------- | ---------------- |
| **PK**    | **id**                          | **serial**       |
|           | name                            | varchar(50)      |
| **FK**    | userId                          | integer, not null|
|           | created_at                      | timestampz       |
|           | updated_at                      | timestampz       |




Note: Tags are a bonus implementation

| 📋        | `Tags`                          | Data Type        |
| --------- | ------------------------------- | ---------------- |
| **PK**    | **id**                          | **serial**       |
|           | created_at                      | timestampz           |
|           | updated_at                      | timestampz           |