# Wiki for Data Dictionary
## Contents
* User
* Laptop
* History
* Cart

### User
| Field | Type | Key | Constraint | Description |
|--------|--------|--------|--------|--------|
| email | ```String``` | PK | Not Null | email that used to login |
| nickname | ```String``` |  | Not Null | nickname of the user |
| age | ```int``` |  | Not Null | age of the user |
| gender | ```int``` |  | Not Null | gender of the user (0: 남자, 1: 여자, 2: 기타) |
| image | ```Uri``` |  | Nullable | profile image of the user |

