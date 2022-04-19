# Backend Routes

### root
* GET / - root

### users
* POST /api/users - create new user
* GET /api/users/:id - log in user
* PATCH /api/users/:id - update user account
* DELETE /api/users/:id - delete account

### products
* GET /api/products/:id - view specific product

### reviews
* POST /api/reviews - post review
* PATCH /api/reviews/:id - update review
* DELETE /api/reviews/:id - delete review

### cart
* POST /api/cart - add item to cart
* GET /api/cart/:id - get users cart
* PATCH /api/cart/:id - update items in cart
* DELETE /api/cart/:id - delete items in cart