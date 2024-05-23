Backend Routes
===============

HTML
-------
+ `GET /` - `StaticPagesController#FrontendIndex`

API Endpoints
--------------

### `users`
+ `POST /api/users` - sign up

### `session`
+ `GET /api/session` - restore session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `products`
+ `GET /api/products` - displays all products 
+ `GET /api/products/:id` - loads a specific product

### `reviews`
+ `POST /api/review` - create a new review
+ `PATCH /api/review/:id` - edit a review
+ `DELETE /api/review/:id` - deletes a review

### `cart_items`
+ `GET /api/cart_items` - redirects to the cart page


