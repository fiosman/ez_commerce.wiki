# Backend Routes
## HTML
* `GET /` `StaticPagesController#root` - Root page of app into which frontend will be rendered 
## Rails API

### `users`
* `PATCH /api/user` - Update user's details
* `POST /api/user` - Create a user

### `session` 
* `DELETE /api/session` - sign out
* `POST /api/session` - sign in

### `products` 
* `POST /api/products` - Create a product
* `DELETE /api/products/:id` - Delete a product
* `PATCH /api/products/:id` - Update a product
* `GET /api/products/:id` - Fetch a product

### `reviews`
* `POST /api/products/:product_id/reviews` - Post a review for a certain product
* `GET /api/products/:product_id/reviews` - Fetch all reviews for a product 

### `categories` 
* `POST /api/products/:product_id/category` - Create a category for a product 
* `DELETE /api/products/:product_id/category` - Delete a product's category

### `orders` 
* `POST /api/user/orders` - Create an order 
* `GET api/user/orders/:id` - Fetch an order's details
* `DELETE api/user/orders/:id` - Delete a user's order

### `cart_items`
* `POST /api/cart/cart_items` - Create an item in a user's cart 
* `DELETE /api/cart/cart_items/:id` - Delete an item from a user's cart
* `UPDATE /api/cart/cart_items/:id` - Update an item within a user's cart

### `cart`
* `POST /api/user/cart` - Create a cart for a user 
* `GET /api/user/cart` - View a user's cart