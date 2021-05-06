# HTML
   *  `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

* `GET /api/users/:id` - returns info about the user
* `POST /api/users` - signs up a new user
* `GET /api/product_reviews/:product_id/users` - returns list of users that reviewed a particular product
* `GET /api/users/:owner_id/:id` - shows a particular product that a particular user manages or owns

### session

* `POST /api/session` - log in
* `DELETE /api/session` - log out

### products

* `GET /api/products/:id` - shows a particular product
* `GET /api/products`- shows all products
* `GET /api/products/search` - used with query string, searches contents of products or product category for search string and returns products related to search

### category

* `GET /api/:category_id` - shows all products that fall under this category

### product_reviews

* `GET /api/users/:user_id/reviews`- shows all reviews that a user has reviewed
* `GET /api/products/:product_id/reviews` - shows all reviews that a product has
* `POST /api/products/:product_id/reviews` - posts a new reply for a product
* `PATCH /api/products/:product_id/reviews/:id` - edits an existing reply for a product
* `DELETE /api/products/:product_id/reviews/:id` - deletes an existing reply for a product

### products_in_cart

* `GET /api/products/:product_id`- shows all items in the cart
 
