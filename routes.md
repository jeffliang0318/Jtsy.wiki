# Routes
## Frontend Routes
* `login`
* `signup`
* `home`(product list)
* `users/:userId`
* `users/:userId/shoppongCart`
* `products/new`
* `products/:productId`(product & reviews)
* `products/:productId/edit`
## API Endpoints
### `users`
* method:`GET` url:`/api/users/:userId` - return user info
* method:`POST` url:`/api/users` - signin
### `session`
* method:`POST` url:`/api/session` - login
* method:`DELETE` url:`/api/session` - logout
### `products`
* method:`GET /api/products` -index, return all products
* method:`GET /api/products/:productId` -return product
* method:`POST /api/products` -create new item(for sell)
* method:`PATCH /api/products/:productId/edit` update item info(quantity?)
* method:`DELETE /api/products/:productId` (sold out)
