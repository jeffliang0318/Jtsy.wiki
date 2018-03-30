# Routes
## Frontend Routes
* `login`
* `signup`
* `home`(product list)
* `user/:userId`
* `user/:userId/shoppongCart`
* `product/new`
* `product/:productId`(product & reviews)
* `product/:productId/edit`
## API Endpoints
### `users`
* method:`GET` url`/api/users`
* method:`POST` url`/api/users`
* method:`DELETE` url`/api/users`??
### `products`
* method:`GET` url`/api/products` index
* method:`GET` url`/api/products/productId` item&reviews?
* method:`POST` url`/api/products` create new item(for sell)
* method:`PATCH` url`/api/products/productId` update item info(quantity?)
* method:`DELETE` url`/api/products` (sold out)
