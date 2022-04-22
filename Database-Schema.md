# Database Schema

## `users`
| column name | data type  | details  |
|---|---|---|
|  `id` |  integer | not null, primary key  |
|  `name` | string  | not null |
|  `email` | string  | not null, indexed, unique  |
| `password_digest`  | string  | not null  |
| `session_token`  | string  | not null, indexed, unique  |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many reviews`
* `has_one cart`

## `products`
| column name | data type  | details  |
|---|---|---|
|  `id` |  integer | not null, primary key  |
|  `name` | string  | not null  |
|  `description`  | text  | not null  |
|  `category` | string  | not null, indexed  |
| `price`  | float  | not null |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

* `has_many reviews`


## `reviews`
| column name | data type  | details  |
|---|---|---|
|  `id` |  integer | not null, primary key  |
|  `user_id` | integer  | not null, indexed, unique  |
|  `product_id` | integer  |  not null, indexed |
|  `body` | text  | not null  |
|  `rating` | integer  | not null  |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

* `belongs_to user`
* `belongs_to product`
* index on `user_id`
* index on `product_id`

## `cart`
| column name | data type  | details  |
|---|---|---|
|  `id` |  integer | not null, primary key  |
|  `user_id` |  integer |  not null, indexed, unique |
|  `product_id` |  integer | not null, indexed  |
|  `quantity` | integer  |  not null |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

* `belongs_to user`
* `has_many products`
* index on `user_id`
* index on `product_id`