# React Component Hierarchy with Wireframes
## Functional Component Hierarchy

* `Root`
   * `App`
      * `NavBar`
      * `MainPage`
      * `Footer`
## NavBar
* `NavBar`
   * Components:
     * `SessionButtonsContainer` + `SessionButtons`
        * State: `session` 
     * `ProductSearchIndexContainer` + `ProductSearchIndex`
         * Route: `/#/`
         * State: `ui`
         * Components:
              * `ProductSearchIndex`
              * State: none(will be made with separate ajax)

![index](https://github.com/jeffliang0318/Jtsy/blob/master/img/search.png)

**Note:** All other components are rendered inside of `MainPage`
## ProductsList
* `ProductsIndexContainer` + `ProductsIndex`
   * Route: `/#/`
   * State: `users`,`products`
   * Components:
     * `ProductsIndexItem`
        * State: `users[:id]`,`products[:id]`

![index](https://github.com/jeffliang0318/Jtsy/blob/master/img/index.png)

* `ProductShowContainer` + `ProductShow`
   * Route: `/#/products/:productId`
   * State: `users[:id]`,`products[:id]`

![index](https://github.com/jeffliang0318/Jtsy/blob/master/img/productShow.png)

* `ProductFormContainer` + `ProductForm`
   * Route: `/#/products/new` and `/#/products/:productId/edit`
   * State: `errors.productForm`

![index](https://github.com/jeffliang0318/Jtsy/blob/master/img/productCreate.png)

## Session
* `SessionFormContainer` + `SessionForm`
   * Route: `/#/login` and `/#/signup`
   * State: `errors.login`

![index](https://github.com/jeffliang0318/Jtsy/blob/master/img/productForm.png)

## User
* `UserShowContainer` + `UserShow`
   * Route: `/#/users/:userId`
   * State: `users[:id]`

![index](https://github.com/jeffliang0318/Jtsy/blob/master/img/userShow.png)

## ShoppingCart
* `ShoppingCartContainer` + `ShoppingCartIndex`
   * Route: `/#/users/:userId`
   * State: `users[:id]`,`products`
   * Components:
        * `ShoppingCartIndexItem`
           * State: `products[:id]`

![index](https://github.com/jeffliang0318/Jtsy/blob/master/img/shoppingCart.png)