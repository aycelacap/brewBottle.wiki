### Postgres Database Schema

## `users` 
| **Column Name**   | **Data Type** | **Details**.              |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

 
## `items`
| **Column Name** | **Data Type** | **Details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `category_id`   | integer       | not null, indexed, foreign key |
| `name`          | string        | not null                       |
| `description`   | text          | not null                       |
| `price`         | float         | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* category_id references 'category', index

## `cart`
| **Column Name** | **Data Type** | **Details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `user_id`       | integer       | not null, indexed, foreign key |
| `item_id`       | integer       | not null, indexed, foreign key |
| `checked_out`   | boolean       | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* user_id may be null to allow logged-out users to still add items to a cart

## `cart_items`
| **Column Name** | **Data Type** | **Details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `item_id`       | integer       | not null, indexed, foreign key |
| `cart_id`       | integer       | not null, indexed, foreign key |
| `quantity`      | integer       | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* item_id references items

## `categories`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          | 
| `name`          | string        | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* coffee, brewing supplies