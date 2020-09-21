# Frontend Routes and Components

The below routes/component structure shows which components get rendered on the frontend given a route. 

* `/`
  * `Splash`
* `/login` 
  * `SessionForm `
* `/signup `
  * `SessionForm` 
* `/user/dashboard`
  * `UserDashboard`
* `/user/admin`
  * `AdminDashboard`
    * `ProductForm` 
    * `AnalyticsIndex`
* `/products/`
  * `ProductsIndex` 
    * `ProductIndexItem`
    * `SearchItem`
    * `ProductFilter`
* `/products/:productId` 
  * `ProductShow`
  * `ReviewForm`
  * `ProductReviewsIndex`
* `/user/cart`
  * `CartShow` 
  * `CartItemsIndex`
* `/user/orders` 
  * `OrdersIndex` 