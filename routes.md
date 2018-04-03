# Routes
## Frontend Routes
* `login`
* `signup`
* `home`(product list)
* `users/:userId` (User profile and shoppingCart)
* `products/new`
* `products/:productId`(product)
* `products/:productId/edit`
* `products/:productId/reviews`(reviews)
* `products/:productId/reviews/new`(add review)
* `products/:productId/reviews/:reviewId/edit`(edit review)
## API Endpoints
### `users`
* method:`GET` url:`/api/users/:user_id` - return user info
* method:`POST` url:`/api/users` - signin
### `session`
* method:`POST` url:`/api/session` - login
* method:`DELETE` url:`/api/session` - logout
### `products`
* method:`GET /api/products` -index, return all products
* method:`GET /api/products/:product_id` -return product
* method:`POST /api/products` -create new item(for sell)
* method:`PATCH /api/products/:product_id/edit` update item info(quantity?)
* method:`DELETE /api/products/:product_id` (sold out)
### `reviews`
* method:`GET /api/products/:product_id/reviews` -all the reviews for the product
* method:`POST /api/products/:product_id/reviews/new` -create review
* method:`PATCH /api/products/:product_id/reviews/:review_id/edit` -edit review
* method:`DELETE /api/products/:product_id/reviews/:review_id` -delete review