# Database Schema

## users
| column name | data type  | details  |
|---|---|---|
|  id |  integer | not null, primary key  |
|  name | string  | not null, indexed, unique  |
|  email | string  | not null, indexed, unique  |
| password_digest  | string  | not null  |
| session_token  | string  | not null, indexed, unique  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

## products
| column name | data type  | details  |
|---|---|---|
|  id |  integer | not null, primary key  |
|  name | string  | not null, indexed  |
|  description  | text  | not null  |
|  category | string  | not null, indexed  |
| price  | integer  | not null |



## reviews
| column name | data type  | details  |
|---|---|---|
|  id |  integer | not null, primary key  |
|  user_id | integer  | not null, indexed, unique  |
|  email | string  | not null  |
|  product_id | integer  |  not null, indexed, unique |
|  body | text  | not null  |
|  rating | integer  | not null  |


## cart
| column name | data type  | details  |
|---|---|---|
|  id |  integer | not null, primary key  |
|  user_id |  integer |  not null, indexed, unique |
|  product_id |  integer | not null, indexed  |
|  quantity | integer  |  not null |
