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

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | bigint    | not null, primary key          |
| `lister_id`      | bigint    | not null, indexed, foreign key |
| `street_number`  | integer   | not null                       |
| `street_address` | string    | not null                       |
| `unit_number`    | string    |                                |
| `city`           | string    | not null                       |
| `state`          | string    | not null                       |
| `zipcode`        | integer   | not null, indexed              |
| `price`          | integer   | not null, indexed              |
| `home_type`      | string    | not null                       |
| `num_beds`       | decimal   | not null                       |
| `num_baths`      | decimal   | not null                       |
| `square_feet`    | integer   | not null                       |
| `description`    | text      |                                |
| `sale_type`      | string    | not null                       |
| `air_con`        | string    |                                |
| `latitude`       | string    |                                |
| `longitude`      | string    |                                |
| `year_built`     | integer   | not null                       |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

* index on `lister_id`
* `lister_id` references `users`
* index on zipcode
* index on price
* `belongs_to lister`

## `favorites`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `user_id`    | bigint    | not null, indexed, foreign key |
| `listing_id` | bigint    | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `user_id`
* `user_id` references `users`
* index on `listing_id`
* `listing_id` references `listings`

