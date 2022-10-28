# Database Schema: 

## ```users```

|  column name|  data type | details  |
|---|---|---|
| ```id``` |  bigint |  unique, not_null | 
|  ```first_name``` |  string |  not_null | 
|  ```last_name``` |  string |  not_null | 
|  ```email``` |  string |  unique, not_null | 
| ```password_digest``` | string | not_null |
| ```session_token``` | string | unique, not_null |

* ```has_many cart_items```

## ```donuts```

| column name |  data type |  details |
|---|---|---|
| ```id```  |  bigint |  unique, not_null |
| ```name```  |  string |  not_null| 
|  ```type``` |  string |  not_null |
|   ```price```   | bigint |  not_null |
| ```description``` | text | not_null |

* index on ```type```

## ```cart_items```

|  column name |  data type | details  | 
|---|---|---|
|  ```id``` |  bigint |  unique, not_null | 
|  ```donut_id``` | bigint  |   unique, not_null |
| ```quantity``` | bigint | not_null |

* ```belongs_to user```
* foreign_key: ```donut_id```
* index on ```donut_id```






