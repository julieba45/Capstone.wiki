Project Idea: E-Commerce Website, selling plants
-------------------------------
Features:

1. Cart/Orders Management
Methods: GET, READ, UPDATE, DELETE (FULL CRUD)
Logged in and Logged out users can: 
* Add plants to the cart.
* View plants in the cart.
* Modify the quantity of plants in the cart.
* Remove plants from the cart.

2.  Reviews (Partial CRUD):
Methods: GET, UPDATE, EDIT, DELETE
Logged in Users that have made a successful payment can:
* Write a review for a plant.
* Delete their own reviews.
* Logged in/Logged out Users can view all reviews for a plant.

3.  Plant Details (Read):
Methods: GET
* Fetch details of plants such as name, description, price, species, size, and images.

4. Payment (Partial CRUD):
Methods: GET, CREATE, DELETE
Logged in Users can:
* Make a payment for an order.
* View past payments and order history.
* Cancel a payment.
* Some details:
    * Calculate taxes based on the customer's location using an API.
    * Simulated Order Tracking:
    * Display the status of orders, including a map with a marker at the customer's location for delivery tracking. This is based on the Users address that they input.

5. Favorites/Wishlist (FULL CRUD):
Methods: GET, CREATE, DELETE, UPDATE
Logged and Logged out Users can:
* Create a favorites/wishlist  to add their favorite plants.
* View the list of favorite/wishlist plants.
* Delete items(plants) from the favorites/wishlist.
* These favorite plants can also be put in a moodboard/garden.
    * A user can have multiple (gardens).
    * Update: Users can edit a garden: they can move favorite plants from one garden to another garden.

Bonus: Helper ChatBot using AI

--------------------------------
