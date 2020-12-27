# Backend Routes
## HTML
* `GET /` `StaticPagesController#root` - Root page of app into which frontend will be rendered 
## Rails API

### `users`
* `PATCH /api/users/:id` - Update user's details
* `POST /api/users` - Create a user
* `GET /api/users` - View all registered users 

### `session` 
* `DELETE /api/session` - sign out
* `POST /api/session` - sign in

### `cart`
* `GET /api/session/cart` - View a user's cart

### `products` 
* `POST /api/products` - Create a product
* `GET /api/products` - Fetch all products
* `DELETE /api/products/:id` - Delete a product
* `PATCH /api/products/:id` - Update a product
* `GET /api/products/:id` - Fetch a product

### `reviews`
* `POST /api/products/:product_id/reviews` - Post a review for a certain product
* `GET /api/products/:product_id/reviews` - Fetch all reviews for a product 

### `categories` 
* `POST /api/categories` - Create a category
* `DELETE /api/categories/:id` - Delete a category
* `GET /api/categories` - Fetch all categories

### `cart_items`
* `POST /api/line_items` - Create an item in a user's cart 
* `GET /api/line_items` - Fetch all items in a user's cart
* `DELETE /api/line_items/:id` - Delete an item from a user's cart
* `PATCH /api/line_items/:id` - Update an item in a user's cart