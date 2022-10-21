# Database Schema:

## Users

|  ### column name|  ### data type | ### details  |
|---|---|---|
| id  |  bigint |  unique, null:false | 
|  username |  string |  unique, null:false | 
|  email |  string |  unique, null: false | 

## Donuts

| ### column name |  ### data type |  ### details |
|---|---|---|
| id  |  bigint |  unique, null: false |
| name  |  string |  null: false | 
|  type |  string |  null: false |
|   price   | bigint |  null: false |

## (Joins) Users' Donuts

|  ### column name |  ### data type | ### details  | 
|---|---|---|
|  id |  bigint |  unique, null: false | 
|  donut_id | bigint  |   unique, null: false |
|  user_id |  bigint |   unique, null: false  |


