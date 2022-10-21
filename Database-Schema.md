# Database Schema: 

## Users

|  column name|  data type | details  |
|---|---|---|
| id |  bigint |  unique, not_null | 
|  username |  string |  not_null | 
|  email |  string |  not_null | 
| password_digest | string | not_null |
| session_token | string | unique, not_null |

## Donuts

| column name |  data type |  details |
|---|---|---|
| id  |  bigint |  unique, not_null |
| name  |  string |  not_null| 
|  type |  string |  not_null |
|   price   | bigint |  not_null |
| description | text | not_null |

## (Joins) User's Donuts (Cart items)

|  column name |  data type | details  | 
|---|---|---|
|  id |  bigint |  unique, not_null | 
|  donut_id | bigint  |   unique, not_null |
|  user_id |  bigint |   unique, not_null  |

* foreign_key: donut_id
* foreign_key: user_id





