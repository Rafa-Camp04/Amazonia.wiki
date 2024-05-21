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
+ `POST /api/products` - posts a new product to sell
+ `PATCH /api/products/:id` - edit a product post
+ `DELETE /api/products/:id` - deletes a product post

### `reviews`
+ `GET /api/reviews/:id` - loads a specific review
+ `POST /api/review` - create a new review
+ `PATCH /api/review/:id` - edit a review
+ `DELETE /api/review/:id` - deletes a review

### `cart`
+ `GET /api/cart` - redirects to the cart page


