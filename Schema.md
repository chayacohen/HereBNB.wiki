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

- index on email, unique: true 
- index on session_token, unique: true 
- has many listings 
- has many bookings
- has many listings booked 
- has one wishlist 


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

- index on host_id
- index on city (for search bar)
- index on state (for search bar) 
- index on zip_code (for search bar) 
- has many bookings 
- has many on_wishlists

## `bookings`
|column name       | data type  |  details                       |
|---               |---         |---                             |
| `id`             | integer    | not null, primary key          |
| `listing_id`     | integer    | not null, indexed, foreign_key |
| `user_id`        | integer    | not null, indexed, foreign_key |
| `start_date`     | datetime   | not null                       |
| `end_date`       | datetime   | not null                       |
| `price`          | integer    | not null                       |
| `num_adults`     | integer    | not null                       |
| `num_children`   | integer    |                                |
| `num_infants`    | integer    |                                |
| `num_pets`       | integer    |                                |
| `created_at`     | datetime   | not null                       |
| `updated_at`     | datetime   | not null                       |

- index on listing_id
- index on user_id 
- belongs_to listing 
- belongs_to user 

## `wishlist`
|column name       | data type  |  details                       |
|---               |---         |---                             |
| `id`             | integer    | not null, primary key          |
| `listing_id`     | integer    | not null, foreign_key          |
| `user_id`        | integer    | not null, foreign_key, unique  |
| `created_at`     | datetime   | not null                       |
| `updated_at`     | datetime   | not null                       |

- index on listing_id & user_id, unique (user can't have same listing twice on wishlist)
- has many listings 
- belongs to user 