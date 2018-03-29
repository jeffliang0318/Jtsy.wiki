
# Schema

### Users
| column name  | data type | details          |
| ------------- | ------------- | ---------------- |
| id  | integer  | not null, primary key |
| username  | string  | not null, indexed, unique  |
|   password_digest |string | not null|
|session_token|string|not null, indexed, unique|

* user has many sell products and one shopping cart
* has many shopping items through shopping cart
* has many reviews through shopping items

### Shopping Cart
| column name  | data type | details          |
| ------------- | ------------- | ---------------- |
| id  | integer  | not null, primary key |
| user_id  | integer  | not null, foreign key(buyer)  |

* belongs to user
* has many shopping items

### Products
| column name  | data type | details          |
| ------------- | ------------- | ---------------- |
| id  | integer  | not null, primary key |
| shopping_cart_id |	integer|	foreign key|
|user_id|	integer|	not null, foreign key(seller)|
|title|	string	|not null|
|description|	string|	not null|
|quantity|	integer|	not null, default 1|
|pirce	|integer|	not null, minimum $1|

* belongs to seller(user) 
* belongs to shopping cart
* has many reviews


### Reviews
| column name  | data type | details          |
| ------------- | ------------- | ---------------- |
| id  | integer  | not null, primary key |
| user_id|	integer|	not null, foreign key|
|product_id|	integer|	not null, foreign key|
|title|	string|	not null|
|content|	string|	|
|score|	integer|	not null, includes[1,2,3,4,5]|

* belongs to product
