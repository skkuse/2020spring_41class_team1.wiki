# Wiki for Data Dictionary

> This wiki was modified on June 1.


## Contents
* [User](https://github.com/skkuse/2020spring_41class_team1/wiki/Data-Dictionary#user)
  - [User](https://github.com/skkuse/2020spring_41class_team1/wiki/Data-Dictionary#user-1)
  - [History](https://github.com/skkuse/2020spring_41class_team1/wiki/Data-Dictionary#history)
  - [Cart](https://github.com/skkuse/2020spring_41class_team1/wiki/Data-Dictionary#cart)
  - [SearchResult](https://github.com/skkuse/2020spring_41class_team1/wiki/Data-Dictionary#searchresult)
* [Laptop](https://github.com/skkuse/2020spring_41class_team1/wiki/Data-Dictionary#laptop)
  - [HardwareSpec](https://github.com/skkuse/2020spring_41class_team1/wiki/Data-Dictionary#hardwarespec)
  - [Review](https://github.com/skkuse/2020spring_41class_team1/wiki/Data-Dictionary#review)
  - [VendorLink](https://github.com/skkuse/2020spring_41class_team1/wiki/Data-Dictionary#vendorlink)
* [CPU](https://github.com/skkuse/2020spring_41class_team1/wiki/Data-Dictionary#cpu)
* [GPU](https://github.com/skkuse/2020spring_41class_team1/wiki/Data-Dictionary#gpu)

```
User ┬ User
     ├ History
     ├ Cart
     ├ SearchResult
     └ Preference

Laptop ┬ HardwareSpec
       ├ Review
       └ VendorLink

CPU

GPU
```

## User

### User
| Field | Type | Key | Constraint | Description |
|--------|--------|--------|--------|--------|
| email | ```String``` | PK | Not Null | email that used to login |
| nickname | ```String``` |  | Not Null | nickname of the user |
| age | ```int``` |  | Not Null | age of the user |
| gender | ```int``` |  | Not Null | gender of the user |
| image | ```Uri``` |  | Nullable | profile image of the user |

| gender | 0 | 1 | 2 |
|--------|--------|--------|--------|
| | 남자 | 여자 | 기타 |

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

### HardwareSpec
**manufacture와 brand에 사용되는 용어는 일정하게**

| Field | Type | Key | Constraint | Description |
|--------|--------|--------|--------|--------|
| product_code | ```String``` | PK | Not Null | product code |
| manufacture | ```String``` |  | Not Null | 삼성/LG/ASUS/HP/Lenova |
| brand | ```String``` |  | Not Null | category of device(always9, gram...) |
| year | ```int``` | | Not Null | year of produced
| device_type | ```String``` |  | Not Null |  | 2in1, tablet
| display_size | ```float``` |  | Nullable | inch |
| display_type | ```boolean``` | | Nullable | true: touchable/false: can not touch |
| weight | ```float``` |  | Not Null | kg |
| cpu_id | ```String``` |  | Not Null |  |
| gpu_id | ```String``` |  | Nullable |  |
| ram_size | ```int``` |  | Not Null | GB |
| battery_size | ```float``` |  | Not Null | Wh |
| storage_size | ```int``` |  | Not Null | GB |
| storage_type | ```boolean``` |  | Not Null | true: SSD/false: HDD |
| OS | ```String``` |  | Not Null | Window/Mac/null |
| tenkey | ```boolean``` |  | Not Null | true: have ten key/false: ten key less |
| minPrice | ```int``` | | Not Null | |

**manufacture**
| 삼성전자 | LG전자 | Acer | Asus | Dell | HP | Lenovo | MSI | Microsoft | 
|--------|--------|--------|--------|--------|--------|--------|--------|--------|

**OS**
| Window 10 | Mac | Linux | Chrome | null |
|--------|--------|--------|--------|--------|

**device_type**
| Ultrabook | Netbook/Tablet | High Performance |
|--------|--------|--------|


### Review
**각 field 점수를 평균냄**
ex) weight 리뷰가 100 0 100 0 -> 50
| Field | Type | Key | Constraint | Description |
|--------|--------|--------|--------|--------|
| product_code | ```String``` | PK | Not Null | |
| weight | ```int``` |  | Nullable | 가볍다/적당하다: 100, 무겁다: 0 |
| battery | ```int``` |  | Nullable | 배터리가 오래간다: 100, 빨리 꺼진다: 0 |
| graphic | ```int``` |  | Nullable | 게임/그래픽 프로그램이 잘 돌아간다: 100, 색감 표현이 안좋다: 0 |
| performance | ```int``` |  | Nullable | 빠르다: 100, 버벅인다/느리다: 0 |
| screenSize | ```int``` |  | Nullable | 화면이 크다: 100, 생각보다 작다: 0|
| design |  ```int``` |  | Nullable | 이쁘다: 100, 별로다: 0|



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
| Field | Type | Key | Constraint | Description |
|--------|--------|--------|--------|--------|
| name | ```String``` | PK | Not Null | product code of the laptop |
| manufacture | ```String``` |  | Not Null | Intel, AMD |
| type | ```String``` |  | Not Null | i9, i7, i5, ... |
| core | ```int``` |  | Not Null | num of core of the cpu |
| score | ```String``` |  | Not Null | cpu 종류별로 점수 표 만들어놓은 사이트 있는데, 거기 참고해서 작성 |

**OS**
| Intel | AMD |
|--------|--------|

### GPU
| Field | Type | Key | Constraint | Description |
|--------|--------|--------|--------|--------|
| name | ```String``` | PK | Not Null | product code of the gpu |
| manufacture | ```String``` |  | Not Null | Intel, AMD, NVIDIA |
| type | ```String``` | | Not Null | ex) GeForce...
| vram | ```int``` |  | Not Null | vram capacity |
| score | ```String``` |  | Not Null | gpu 종류별로 점수 표 만들어놓은 사이트 있는데, 거기 참고해서 작성 |

**manufacture**
| Intel | AMD | NVIDIA |
|--------|--------|--------|
