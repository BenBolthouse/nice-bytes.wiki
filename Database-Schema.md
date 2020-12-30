| 📋        | `Users`                         | Data Type            |
| --------- | ------------------------------- | -------------------- |
| **PK**    | **Id**                          | **serial**           |
|           | Username                        | varchar(20), unique, not null  |
|           | Email                           | varchar(255), unique, not null |
|           | FirstName                       | varchar(50)          |
|           | LastName                        | varchar(50)          |
|           | PasswordHash                    | varchar(255)         |

| 📋        | `Reviews`                       | Data Type             |
| --------- | ------------------------------- | --------------------  |
| **PK**    | **Id**                          | **serial**            |
|           | SpotID                          | Integer, not null, FK |
|           | UserId                          | Integer, not null, FK |
|           | Stars                           | Integer MAX(5)        | 
|           | Title                           | Varchar(50)           | 
|           | Body                            | Text                  | 


| 📋        | `Spots`                         | Data Type            |
| --------- | ------------------------------- | --------------------  |
| **PK**    | **Id**                          | **serial**            |
|           | GlobalId                        | Integer, not null, FK |
|           | TypeId                          | Integer, not null, FK |
|           | Name                            | varchar(50), not null | 
|           | Description                     | Text                  | 


| 📋        | `Spot Types`                    | Data Type             |
| --------- | ------------------------------- | --------------------  |
| **PK**    | **Id**                          | **serial**            |
|           | Type                            | varchar(20), not null |

| 📋        | `Collection Spots` (Join)       | Data Type             |
| --------- | ------------------------------- | --------------------  |
| **PK**    | **Id**                          | **serial**            |
|           | UserId                          | Integer, not null, FK |
|           | SpotId                          | Integer, not null, FK |
|           | hasVisited                      | Boolean               |
|           | wantToVisit                     | Boolean               |


| 📋        | `EstablishmentCollections`      | Data Type        |
| --------- | ------------------------------- | ---------------- |
| **PK**    | **Id**                          | **serial**       |
|           | Name                            | Varchar(50)      |




Note: Tags are a bonus implementation

| 📋        | `Tags`                          | Data Type        |
| --------- | ------------------------------- | ---------------- |
| **PK**    | **Id**                          | **serial**       |