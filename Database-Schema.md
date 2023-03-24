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