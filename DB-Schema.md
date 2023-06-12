# Postgres Database Schema

## `Users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many saves`
  
## `Saves`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `listing_id`      | bigint    | not null, primary key          |
| `user_id`         | bigint    | not null, indexed, foreign key |        
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `belongs_to user`
+ index on `[:id, :user_id]

## `Listings`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `street_address`     | string    | not null                       |
| `city`               | string    | not null                       |
| `state`              | string    | not null                       |
| `zip code`           | integer   | not null                       |
| `bed`                | integer   | not null                       |
| `bath`               | integer   | not null                       |
| `sqft`               | integer   | not null                       |
| `lot_size`           | integer   | not null                       |
| `type`               | string    | not null                       |
| `description`        | text      | not null                       |
| `price`              | integer   | not null                       |
| `year_built`         | integer   | not null                       |
| `owner_id`           | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ index on `id`