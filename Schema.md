# Users 
| **Column Name**   | **Data Type** | **Details**.              |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |

* a user has one cart
* a user has many items

 
# Items

| **Column Name** | **Data Type**  | **Details**           |
|-----------------|----------------|-----------------------|
| `id`            | integer        | not null, primary key |
| `buyer_id`      | integer        | not null, unique      |
| `title`         | string         | not null, unique      |
| `description`   | text           | not null, unique      |
| `amount`        | integer        | not null              |

* an item belongs to a buyer (user)
* an item has many buyers (users)
* many items can belong to one buyer

# Cart
| **Column Name** | **Data Type**  | **Details**                   |
|-----------------|----------------|-------------------------------|
| id              | integer        | not null, unique, primary key |
| buyer_id        | integer        | not null, unique, indexed     |

* a cart belongs to one buyer (user)



