### HTML
* `GET/` `StaticPagesController#root`

### API Endpoints
### `users`
* `GET /api/users/:id` - returns user information and cart_items
* `POST /api/users` - sign up

### `session`
* `POST /api/users` - log in
* `DELETE /api/session` - log out

### `items`
* `GET /api/items/:id` - returns all items (ie render coffee & non-coffee items), filtered by id

### `category`
* `GET /api/category` - returns specified category (filtered by data/params)

### `cart_items (CRUD)`
* `POST /api/cart_items/:user_id/items` - add an item to the cart
* `DELETE /api/cart_items/:user_id/items` - remove an item to the cart



