# Users 
| **Column Name**   | **Data Type** | **Details**.              |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

* a user has one cart
* a user has many items

 
# Items
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `category_id`   | integer       | not null, indexed, foreign key |
| `item_name`     | string        | not null                       |
| `description`   | string        | not null                       |
| `price`         | float         | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* an item belongs to a buyer (user)
* an item has many buyers (users)
* many items can belong to one buyer

# Cart
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `user_id`       | integer       | not null, indexed, foreign key |
| `item_id`       | integer       | not null, indexed, foreign key |
| `checked_out`   | boolean       | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

# Cart_items
## `cart_items`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `item_id`       | integer       | not null, indexed, foreign key |
| `cart_id`       | integer       | not null, indexed, foreign key |
| `quantity`      | integer       | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |


* a cart belongs to one buyer (user)


## `category`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
