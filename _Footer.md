User Management

<ALREADY DONE FOR US>
Register: POST /api/users/register
Login: POST /api/users/login
Get Current User Details: GET /api/users/current
Update Current User Details: PUT /api/users/current
Delete Current User: DELETE /api/users/current
Get Specific User Details: GET /api/users/:userId
<------------------------------------------------->

* Plant Management
* Get All Plants: GET /api/plants
* Get Plant Details: GET /api/plants/:plantId


* Cart Management
* Add Plant to Cart: POST /api/cart
* Get All Order/Cart Details: GET /api/orders/:orderId
* Update Cart Item Quantity: PUT /api/cart/:plantId //this would change the quantity of a specific plant in the user's cart
* Remove Plant from Cart: DELETE /api/cart/:plantId // this would remove a specific plant from the user's cart 

* Order Management
* Checkout a cart: PUT /api/orders        
//Plan: changing is_checked_out for a certain order, not creating anything (filter by current_user.id and isCheckOut=False, filtering to grab a specific order)  //this works because a current user only has one cart, and you are making sure that your filtering by the current user. 

* Get Order Details: GET /api/orders/:orderId
* Get All Orders for Current User: GET /api/orders/current

Review Management 
* Create a Review for a specific plant: POST /api/reviews/:plantId
* Get All Reviews for a Plant: GET /api/plants/:plantId/reviews
* Delete Review for a specific plant: DELETE /api/plants/:plantId/:reviewId

Payment Management
* Make Payment: POST /api/payments/:orderId
* Get Payment Details: GET /api/payments/:paymentId (DONT NEED THIS??)
* Get All Payments for Current User: GET /api/payments
* Cancel Payment: DELETE /api/payments/:paymentId

Favorites/Garden Management
* Add Plant to Favorites/garden: POST /api/favorites
* Remove Plant from Favorites/Wishlist: DELETE /api/favorites/:plantId
* Update Favorites/Wishlist: PUT /api/favorites/:gardenname/plant/:plantId
* Get All Favorites/Gardens for Current User: GET /api/favorites/current
* Get Garden Details: GET /api/favorites/:gardenname
* Delete Entire Garden: DELETE /api/gardens/:favoritesId
* DELETE a specific plant from a specific garden: /api/favorites/:gardenName/plant/:plantId 


notes:
each user can have multiple gardens (favorites lists), and each garden can contain multiple plants. 

:gardenName is the name of the garden that the operation is being performed on, and :plantId is the ID of the plant being added, removed, or updated.
