| 📋        | `Users`                         | Data Type            |
| --------- | ------------------------------- | -------------------- |
| **PK**    | **id**                          | **serial**           |
|           | username                        | varchar(20), unique, not null  |
|           | email                           | varchar(50), unique, not null |
|           | firstName                       | varchar(50)          |
|           | lastName                        | varchar(50)          |
|           | passwordHash                    | varchar(255)         |
|           | createdAt                       | timestampz           |
|           | updatedAt                       | timestampz           |

| 📋        | `Reviews`                       | Data Type             |
| --------- | ------------------------------- | --------------------  |
| **PK**    | **id**                          | **serial**            |
| **FK**    | spotId                          | integer, not null     |
| **FK**    | userId                          | integer, not null     |
|           | stars                           | integer MAX(5)        | 
|           | title                           | varchar(50)           | 
|           | body                            | text                  | 
|           | createdAt                       | timestampz            |
|           | updatedAt                       | timestampz            |


| 📋        | `Spots`                         | Data Type             |
| --------- | ------------------------------- | --------------------  |
| **PK**    | **id**                          | **serial**            |
|           | name                            | varchar(50), not null | 
|           | description                     | text                  |
|           | imgUrl                          | string                |
|           | type                            | varchar(50), not null |
|           | createdAt                       | timestampz            |
|           | updatedAt                       | timestampz            | 



| 📋        | `SpotCollections` (Join)        | Data Type             |
| --------- | ------------------------------- | --------------------  |
| **PK**    | **id**                          | **serial**            |
| **FK**    | collectionId                    | integer, not null     |
| **FK**    | spotId                          | integer, not null     |
|           | createdAt                       | timestampz            |
|           | updatedAt                       | timestampz            |


| 📋        | `Collections`                   | Data Type        |
| --------- | ------------------------------- | ---------------- |
| **PK**    | **id**                          | **serial**       |
|           | name                            | varchar(50)      |
| **FK**    | userId                          | integer, not null|
|           | createdAt                       | timestampz       |
|           | updatedAt                       | timestampz       |
