# users

| **column Name**     | **data type** | **details**                   |
|-----------------|-----------|---------------------------|
| `id`             | bigint    | not null, primary key     |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `email`           | string    | not null, unique, indexed |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, unique, indexed |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

# Listings 

| **column Name**    | **data type** | **details**               |
|----------------|-----------|-----------------------|
| `id`             | bigint    | not null, primary key |
| `host_id`        | bigint    | not null, foreign key |
| `street_address` | string    | not null, unique      |
| `zip_code`      | string    | not null              |
| `city`           | string    | not null              |
| `state`          | string    | not null              |
| `country`        | string    | not null              |
| `property_type`  | string    | not null              |
| `max_guests`     | integer   | not null              |
| `nightly_price`  | integer   | not null              |
| `cleaning_fee`   | integer   | not null              |
| `description`    | text      | not null              |
| `num_bathrooms`  | float     | not null              |
| `num_bedrooms`   | integer   | not null              |
| `num_beds`       | integer   | not null              |
| `lat`            | float     | not null              |
| `long`           | float     | not null              |
| `created_at`     | datetime  | not null              |
| `updated_at`     | datetime  | not null              |