| 📋        | `Users`                         | Data Type            |
| --------- | ------------------------------- | -------------------- |
| **PK**    | **Id**                          | **serial**           |
|           | Username                        | varchar(20), unique, not null  |
|           | Email                           | varchar(255), unique, not null |
|           | FirstName                       | varchar(50)          |
|           | LastName                        | varchar(50)          |
|           | PasswordHash                    | varchar(255)         |

| 📋        | `Joints`                        | Data Type            |
| --------- | ------------------------------- | -------------------- |
| **PK**    | **Id**                          | **serial**           |
|           | GlobalId                        | UUID                 |
|           | Name                            | varchar(50), not null|

| 📋        | `EstablishmentCollections`      | Data Type        |
| --------- | ------------------------------- | ---------------- |
| **PK**    | **Id**                          | **serial**       |

Note: Tags are a bonus implementation

| 📋        | `Tags`                          | Data Type        |
| --------- | ------------------------------- | ---------------- |
| **PK**    | **Id**                          | **serial**       |