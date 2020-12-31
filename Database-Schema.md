| 📋        | `Users`                         | Data Type            |
| --------- | ------------------------------- | -------------------- |
| **PK**    | **Id**                          | **serial**           |
|           | username                        | varchar(20), unique, not null  |
|           | email                           | varchar(50), unique, not null |
|           | firstName                       | varchar(50)          |
|           | lastName                        | varchar(50)          |
|           | passwordHash                    | varchar(255)         |
|           | created_at                      | timestampz           |
|           | updated_at                      | timestampz           |

| 📋        | `Reviews`                       | Data Type             |
| --------- | ------------------------------- | --------------------  |
| **PK**    | **Id**                          | **serial**            |
| **FK**    | spotID                          | integer, not nul.     |
| **FK**    | userId                          | integer, not null     |
|           | stars                           | integer MAX(5)        | 
|           | title                           | varchar(50)           | 
|           | body                            | text                  | 
|           | created_at                      | timestampz            |
|           | updated_at                      | timestampz            |


| 📋        | `Spots`                         | Data Type             |
| --------- | ------------------------------- | --------------------  |
| **PK**    | **Id**                          | **serial**            |
|           | name                            | varchar(50), not null | 
|           | description                     | text                  |
|           | img_url                         | string                |
|           | type                            | varchar(50), not null |
|           | created_at                      | timestampz            |
|           | updated_at                      | timestampz            | 



| 📋        | `SpotCollections` (Join)        | Data Type             |
| --------- | ------------------------------- | --------------------  |
| **PK**    | **Id**                          | **serial**            |
| **FK**    | collectionId                    | integer, not null     |
| **FK**    | spotId                          | integer, not null     |
|           | created_at                      | timestampz            |
|           | updated_at                      | timestampz            |


| 📋        | `Collections`                   | Data Type        |
| --------- | ------------------------------- | ---------------- |
| **PK**    | **Id**                          | **serial**       |
|           | name                            | varchar(50)      |
| **FK**    | userId                          | integer, not null|
|           | created_at                      | timestampz       |
|           | updated_at                      | timestampz       |




Note: Tags are a bonus implementation

| 📋        | `Tags`                          | Data Type        |
| --------- | ------------------------------- | ---------------- |
| **PK**    | **Id**                          | **serial**       |
|           | created_at                      | timestampz           |
|           | updated_at                      | timestampz           |