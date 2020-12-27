# Frontend Routes and Components

The below routes/component structure shows which components get rendered on the frontend given a route. 

* `Global`
  * `Greeting`
* `/`
  * `Splash`
  * `ProductList`
  * `Filter`
  * `ProductListItem`
* `/login` 
  * `SessionForm `
* `/signup `
  * `SessionForm` 
* `/admin`
  * `AdminDash`
  * `AdminNavBar`
    * `/admin/product/new` 
      * `ProductForm`
    * `/admin/product/:productId/edit`
      * `ProductForm`
    * `/admin/category/new`
      * `CategoryForm`
    * `/admin/inventory` 
      * `InventoryIndex`
      * `InventoryIndexItem`
* `/products/:productId` 
  * `ProductShow`
  * `ReviewIndex`
  * `StarRating`
  * `AddCartItem`
    * `/products/:productId/review`
      * `ReviewForm`
* `/cart`
  * `Cart` 
  * `LineItem`