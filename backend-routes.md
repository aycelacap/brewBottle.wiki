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

### `categories`
* `GET /api/categories` - returns specified category (filtered by data/params)

### `carts`
* `GET /api/carts/:id` - returning a users cart
* `POST /api/carts/:cart_id/items/` - add an item to the cart
* `DELETE /api/carts/:cart_id/items/:id` - remove an item to the cart
* `PATCH /api/carts/:cart_id/items/:id` - update an item in user's cart


