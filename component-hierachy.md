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

**Note:** All other components are rendered inside of `MainPage`
## ProductsList
* `ProductsIndexContainer` + `ProductsIndex`
   * Route: `/#/`
   * State: `users`,`products`
   * Components:
     * `ProductsIndexItem`
        * State: `users[:id]`,`products[:id]`
* `ProductShowContainer` + `ProductShow`
   * Route: `/#/products/:productId`
   * State: `users[:id]`,`products[:id]`
* `ProductFormContainer` + `ProductForm`
   * Route: `/#/products/new` and `/#/products/:productId/edit`
   * State: `errors.productForm`
## Session
* `SessionFormContainer` + `SessionForm`
   * Route: `/#/login` and `/#/signup`
   * State: `errors.login`
## User
* `UserShowContainer` + `UserShow`
   * Route: `/#/users/:userId`
   * State: `users[:id]`
## ShoppingCart
* `ShoppingCartContainer` + `ShoppingCartIndex`
   * Route: `/#/users/:userId`
   * State: `users[:id]`,`products`
   * Components:
        * `ProductsIndexItem`
           * State: `products[:id]`