# Postgres Database Schema

 ## `users`

|column name       | data type  |  details                  |
|---               |---         |---                        |
| `id`             | integer    | not null, primary key     |
| `email`          | string     | not null, indexed, unique |
| `first_name`     | string     | not null                  |
| `last_name`      | string     | not null                  |
| `password_digest`| string     | not null                  |
| `session_token`  | string     | not null, indexed, unique |
| created_at       | datetime   | not null                  |
| updated_at       | datetime   | not null                  |


## `listings`
|column name       | data type  |  details                       |
|---               |---         |---                             |
| `id`             | integer    | not null, primary key          |
| `title`          | string     | not null                       |
| `about`          | text       | not null                       |
| `host_id`        | integer    | not null, indexed, foreign_key |
| `city`           | string     | not null, indexed              |
| `state`          | string     | not null, indexed              |
| `zip_code`       | string     | not null, indexed              |
| `pets_allowed`   | boolean    | not null                       |
| `num_beds`       | integer    | not null                       |
| `created_at`     | datetime   | not null                       |
| `updated_at`     | datetime   | not null                       |

## `bookings`
|column name       | data type  |  details                       |
|---               |---         |---                             |
| `id`             | integer    | not null, primary key          |
| `listing_id`     | integer    | not null, indexed, foreign_key |
| `start_date`     | datetime   | not null                       |
| `end_date`       | datetime   | not null                       |
| `price`          | integer    | not null                       |
| `num_adults`     | integer    | not null                       |
| `num_children`   | integer    |                                |
| `num_infants`    | integer    |                                |
| `num_pets`       | integer    |                                |
| `created_at`     | datetime   | not null                       |
| `updated_at`     | datetime   | not null                       |


## `wishlist`
|column name       | data type  |  details                       |
|---               |---         |---                             |
| `id`             | integer    | not null, primary key          |
| `listing_id`     | integer    | not null, foreign_key          |
| `user_id`        | integer    | not null, foreign_key, unique  |
| `created_at`     | datetime   | not null                       |
| `updated_at`     | datetime   | not null                       |


