# users

| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| email | string | not null, indexed, unique |
| username | string | not null, indexed, unique, limit: 15 |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null
| updated_at | datetime | not null__

* index on `email, unique: true`
* index on `username`
* index on `session_token, unique: true`

# products

| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| title | string | not null |
| owner_id | string | not null |
| price | float| not null |
| category | string | not null |
| inventory | float | not null |
| created_at | datetime | not null
| updated_at | datetime | not null

* index on `product_id`
* `owner_id` reference `users`

# product reviews

| owner | string | not null, primary key |
| --- | --- | --- |
| rating | integer | not null |
| body | string | not null |
| username | string | not null |
| user_id | integer | not null, foreign key |
| product_id | integer | not null, foreign key |
| created_at | datetime | not null
| updated_at | datetime | not null

* index on `[:product_id, :user_id], unique: true`
* `user_id` references `users`
* `product_id` references `products`

# products_in_cart

| id | string | not null |
| --- | --- | --- |
| quantity | float | not null |
| product_id | integer | not null, foreign key |
| created_at | datetime | not null
| updated_at | datetime | not null

* `product_id` references `product`
* index on `product_id, unique: true`



