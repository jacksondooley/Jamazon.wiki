# Backend Routes

### root
* `GET /` - StaticPagesController#root

### users
* `POST /api/users` - create new user
* `GET /api/users/:id` - get current user account information
* `PATCH /api/users/:id` - update user account
* `DELETE /api/users/:id` - delete account

### session
* `POST /api/session` - login
* `DELETE /api/session` - logout

### products
* `GET /api/products/:id` - view specific product

### category
* `GET /api/category/:id` - returns specific category

### reviews
* `POST /api/reviews` - post review
* `PATCH /api/reviews/:id` - update review
* `DELETE /api/reviews/:id` - delete review

### cart
* `POST /api/cart` - add item to cart
* `GET /api/cart/:id` - get users cart
* `PATCH /api/cart/:id` - update items in cart
* `DELETE /api/cart/:id` - delete items in cart