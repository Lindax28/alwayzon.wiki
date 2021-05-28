## HTML
- `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
- `POST /api/users` - sign up

### `products`
- `GET /api/products` - returns relevant products (filtered by `data`/`params`)
- `GET /api/product/:id` - returns a product
- `POST /api/product/:id` - creates a review
- `PATCH /api/product/:id` - edits a review
- `DELETE /api/product/:id` - deletes a review

### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `cart_items`
- `GET /api/cart-items` - returns user's shopping cart
- `POST /api/cart-items` - directs to checkout
- `PATCH /api/cart-items` - edits cart item(s)
- `DELETE /api/cart-items` - deletes cart item(s)