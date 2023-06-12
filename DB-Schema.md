# Postgres Database Schema

## `users`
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
  
## `saves`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `address`         | string    | not null                       |
| `user_id`         | bigint    | not null, indexed, foreign key |        
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `belongs_to user`
+ index on `[:id, :user_id]

## `listings`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `street address`     | string    | not null                       |
| `city`               | string    | not null                       |
| `state`              | string    | not null                       |
| `zip code`           | integer   | not null                       |
| `bed`                | integer   | not null                       |
| `bath`               | integer   | not null                       |
| `sq ft`              | integer   | not null                       |
| `lot size`           | integer   | not null                       |
| `type`               | string    | not null                       |
| `price`              | integer   | not null                       |
| `year built`         | integer   | not null                       |
| `owner_id`           | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ index on `id`