
# Schema

### Users
| column name  | data type | details          |
| ------------- | ------------- | ---------------- |
| `id` | integer  | not null, primary key |
| `email`  | string  | not null, indexed, unique  |
| `name`  | string  | not null, indexed  |
| `password_digest` |string | not null|
| `session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* user `has_many` `sell_products` 
* user `has_one` `shopping_cart`
* user `has_many` `products` through `shopping_cart`
* user `has_many` reviews through `shopping_items`
* index on `email, unique: true`
* index on `session_token, unique: true`

### Shopping Cart
| column name  | data type | details          |
| ------------- | ------------- | ---------------- |
| `id`  | integer  | not null, primary key |
| `user_id`  | integer  | not null, indexed, foreign key(buyer)  |
| `product_id`  | integer  | allow null, indexed|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* belongs_to buyer `user_id` reference to `user`
* index on `user_id`

### Products
| column name  | data type | details          |
| ------------- | ------------- | ---------------- |
| `id`  | integer  | not null, primary key |
| `shopping_cart_id` |	integer|indexed, foreign key|
| `category_id` |	integer|indexed, foreign key|
|`user_id`|	integer|not null, indexed, foreign key(seller)|
|`img_url`|	string	|not null|
|`title`|	string	|not null|
|`description`|	text|	not null|
|`quantity`|	integer|	not null, default 1|
|`price`|float|	not null, minimum 0|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `belongs_to` seller `user_id` reference to `user` 
* `has_many` reviews
* index on `user_id`
* index on `shopping_cart_id`

### Reviews
| column name  | data type | details          |
| ------------- | ------------- | ---------------- |
| `id`| integer  | not null, primary key |
| `user_id`|	integer|indexed, not null, foreign key|
|`product_id`|	integer|indexed, not null, foreign key|
|`title`|	string|	not null|
|`content`|	string|	allow_nil|
|`score`|	integer|	not null, includes[1,2,3,4,5]|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* belongs_to product `product_id` reference to `product`
* index on `user_id`
* index on `product_id`
