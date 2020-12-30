| 📋        | `Users`                         | Data Type            |
| --------- | ------------------------------- | -------------------- |
| **PK**    | **Id**                          | **serial**           |
|           | Username                        | varchar(20), unique, not null  |
|           | Email                           | varchar(255), unique, not null |
|           | FirstName                       | varchar(50)          |
|           | LastName                        | varchar(50)          |
|           | PasswordHash                    | varchar(255)         |

| 📋        | `Spots`                         | Data Type             |
| --------- | ------------------------------- | --------------------  |
| **PK**    | **Id**                          | **serial**            |
|           | GlobalId                        | UUID                  |
|           | Name                            | varchar(50), not null | 
|           | TypeId                          | Integer, not null, FK |


| 📋        | `Spot Types`                    | Data Type             |
| --------- | ------------------------------- | --------------------  |
| **PK**    | **Id**                          | **serial**            |
|           | Type                            | varchar(20), not null |

| 📋        | `Spot Collections`              | Data Type             |
| --------- | ------------------------------- | --------------------  |
| **PK**    | **Id**                          | **serial**            |
|           | UserId                          | Integer, not null, FK |
|           | SpotId                          | Integer, not null, FK |
|           | hasVisited                      | Boolean               |
|           | wantToVisit                     | Boolean               |


| 📋        | `EstablishmentCollections`      | Data Type        |
| --------- | ------------------------------- | ---------------- |
| **PK**    | **Id**                          | **serial**       |

Note: Tags are a bonus implementation

| 📋        | `Tags`                          | Data Type        |
| --------- | ------------------------------- | ---------------- |
| **PK**    | **Id**                          | **serial**       |