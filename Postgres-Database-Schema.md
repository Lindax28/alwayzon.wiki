### `users`

| **column name**  | **data type** | **details**               |
|------------------|---------------|---------------------------|
| `id`             | integer       | not null, primary key     |
| `first_name`     | string        | not null, indexed         |
| `last_name`      | string        | not null, indexed         |
| `email`          | string        | not null, indexed, unique |
| `password_digest`| string        | not null                  |
| `session_token`  | string        | not null, indexed, unique |
| `created_at`     | datetime      | not null                  |
| `updated_at`     | datetime      | not null                  |
- index on `email, unique: true`
- index on `session_token, unique: true`

### `products`

| **column name**| **data type** | **details**           |
|----------------|---------------|-----------------------|
| `id`           | integer       | not null, primary key |
| `name`         | string        | not null              |
| `description`  | text          | not null              |
| `category`     | string        | not null              |
| `price`        | decimal(18,2) | not null              |
| `created_at`   | datetime      | not null              |
| `updated_at`   | datetime      | not null              |

### `cart_items`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `user_id`       | integer       | not null, indexed, foreign key |
| `product_id`    | integer       | not null, indexed, foreign key |
| `quantity`      | integer       | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
- index on `user_id`
- index on `product_id`

### `reviews`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `user_id`       | integer       | not null, indexed, foreign key |
| `product_id`    | integer       | not null, indexed, foreign key |
| `rating`        | integer       | not null                       |
| `title`         | string        | not null                       |
| `body`          | text          | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
- index on `user_id, unique(`user_id, product_id)`
- index on `product_id`
