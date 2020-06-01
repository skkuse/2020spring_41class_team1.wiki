# Wiki for Data Dictionary
## Contents
* User
  - User
  - History
  - Cart
  - SearchResult
* Laptop
  - HardwareSpec
  - Review
* Part
  - CPU
  - GPU

```
User ┬ User
     ├ History
     ├ Cart
     ├ SearchResult
     └ Preference

Laptop ┬ HardwareSpec
       ├ Review
       └ VendorLink

Part ┬ CPU
     └ GPU
```

## User

### User
| Field | Type | Key | Constraint | Description |
|--------|--------|--------|--------|--------|
| email | ```String``` | PK | Not Null | email that used to login |
| nickname | ```String``` |  | Not Null | nickname of the user |
| age | ```int``` |  | Not Null | age of the user |
| gender | ```int``` |  | Not Null | gender of the user (0: 남자, 1: 여자, 2: 기타) |
| image | ```Uri``` |  | Nullable | profile image of the user |

### History
| Field | Type | Key | Constraint | Description |
|--------|--------|--------|--------|--------|
| email | ```String``` | PK/FK | Not Null | email that used to login |
| query_id | ```String``` | PK/FK | Not Null | query id of the laptop |
| preference_id | ```String``` | PK/FK | Not Null | preference id of the user |

### Cart
| Field | Type | Key | Constraint | Description |
|--------|--------|--------|--------|--------|
| email | ```String``` | PK/FK | Not Null | email that used to login |
| product_code | ```String``` | | Not Null | product code of the laptop |
| number | ```int``` | | Not Null | increase numbers from the order registered in cart |

### SearchResult
| Field | Type | Key | Constraint | Description |
|--------|--------|--------|--------|--------|
| email | ```String``` | PK | Not Null | email that used to login |
| query_id | ```String``` | PK/FK | Not Null | query id of the laptop |
| product_code | ```String``` | PK/FK | Not Null | name of the laptop |
| ranking | ```int``` |  | Not Null | ranking of the laptop(ordered by score) |
| score | ```int``` | | Not Null | score of the laptop |

### Preference
| Field | Type | Key | Constraint | Description |
|--------|--------|--------|--------|--------|
| preference_id | ```String``` | PK | Not Null | preference id |
|// have to decide preference type


<br/>


## Laptop

### Laptop
| Field | Type | Key | Constraint | Description |
|--------|--------|--------|--------|--------|
| product_code | ```String``` | PK | Not Null | email that used to login |
| manufacture | ```String``` |  | Not Null | nickname of the user |
| brand | ```String``` |  | Not Null | age of the user |
| device_type | ```String``` |  | Not Null | gender of the user (0: 남자, 1: 여자, 2: 기타) |
| display_size | ```Uri``` |  | Nullable | profile image of the user |
| weight | ```String``` |  | Not Null | kg |
| ram_size | ```String``` |  | Not Null | GB |
| cpu_id | ```String``` |  | Not Null |  |
| gpu_id | ```String``` |  | Nullable |  |
| battery_size | ```String``` |  | Not Null | Wh |
| storage_size | ```String``` |  | Not Null | GB |
| storage_type | ```String``` |  | Not Null | SSD/HDD |




### VendorLink
| Field | Type | Key | Constraint | Description |
|--------|--------|--------|--------|--------|
| product_code | ```String``` | PK | Not Null | product code of the laptop |
| vendor_name | ```String``` |  | Not Null | name of the vendor(11번가, G마켓, 옥션, 쿠팡, 티몬, 인터파크, ..) 11번가에 가격이 다른 여러가지 판매자가 존재할 경우 여러개 만듦. |
| price | ```String``` | | Not Null | '원' 빼고 숫자만
| shipping | ```String``` | | Not null | '원 빼고 숫자만. 무료배송일경우 0 입력
| link | ```String``` | | Not Null | age of the user |


## Part

### CPU

### GPU