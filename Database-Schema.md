# Database Schema: 

## ```users```

|  column name|  data type | details  |
|---|---|---|
| ```id``` |  bigint |  unique, not_null | 
|  ```username``` |  string |  not_null | 
|  ```email``` |  string |  not_null | 
| ```password_digest``` | string | not_null |
| ```session_token``` | string | unique, not_null |

* index on ```username, unique: true```
* index on ```email, unique: true```
* index on ```session_token, unique: true```

## ```donuts```

| column name |  data type |  details |
|---|---|---|
| ```id```  |  bigint |  unique, not_null |
| ```name```  |  string |  not_null| 
|  ```type``` |  string |  not_null |
|   ```price```   | bigint |  not_null |
| ```description``` | text | not_null |

## ```cart_items```

|  column name |  data type | details  | 
|---|---|---|
|  ```id``` |  bigint |  unique, not_null | 
|  ```donut_id``` | bigint  |   unique, not_null |
| ```quantity``` | bigint | not_null |


* foreign_key: ```donut_id```






