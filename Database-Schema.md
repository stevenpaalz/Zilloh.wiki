# Postgres Database Schema

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `email`, unique: true
* index on `session_token`, unique: true
* `has_many listings`
* `has_many favorites`

## `listings`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `lister_id`   | bigint    | not null, indexed, foreign key |
| `address`     | string    | not null, indexed, unique      |
| `unit_number` | string    |                                |
| `city`        | string    | not null                       |
| `state`       | string    | not null                       |
| `zipcode`     | integer   | not null, indexed              |
| `price`       | integer   | not null, indexed              |
| `home_type`   | string    | not null                       |
| `num_beds`    | integer   | not null                       |
| `num_baths`   | integer   | not null                       |
| `square_feet` | integer   | not null                       |
| `description` | text      |                                |

* index on `lister_id`
* index on `address`, unique: true
* index on zipcode
* index on price
* `belongs_to lister`

## `favorites`


