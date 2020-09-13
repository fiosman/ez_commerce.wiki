# MVP List

EzCommerce is a e-commerce web application that simplifies shopping experience for both sellers and buyers. It's simple as sellers adding products, buyers buying them and leaving feedback. 

## User Authentication
* Sign up, log out, log in a user. 
* Restrict user access to certain pages (i.e. regular users cannot create products)
* Persist logged in user state upon page visits
  
## User and Admin Dashboard
* User Dashboard
  * User is able to change password 
  * Ability to view recent purchases
  * View pending transactions  
* Admin Dashboard 
  * Ability to upload/remove products to index page 
  * View list of customers 
  * Basic analytics (e.g. total # of sales, # of completed purchases)  

## Products 

* Feedback 
  * Users are able to leave ratings on products 
  * Ability to share feedback, comment on other users' reviews 
* Filtering 
  * User is able to filter and view products by various attributes (i.e. most purchased, within a certain price range, rating, category) 
* Search 
  * User is able to search products by keyword(s)

## Shopping Cart 
* Add items 
  * Ability to add products to shopping cart
* Checkout 
  * User is able to checkout purchases after a shopping session
* Persistence 
  * Pending purchases in a user's shopping cart are saved upon subsequent page visits 

## Payment processing system 
  * Ability for user to enter payment information into a pre-built secured payment system 
  * Connect with backend API (i.e. change product status from pending to purchased)

