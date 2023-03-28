# Backend Routes

All backend routes are nested within an api namespace. 

## session
* ``` POST /api/session ``` - Log In   
* ``` DELETE /api/session ``` - Log Out
## users
* ```GET /api/users/:id``` - Retrieve Users Profile Information   
* ```POST /api/users``` - Create New Account   
* ```PATCH /api/users/:id``` - Edit Users Profile Information     
* ```DELETE /api/users/:id``` - Delete a User Profile   

## listings
* ```GET /api/listings``` - Get All Listings  
* ```GET /api/listings/:id``` - Get Individual Listing  
* ```POST /api/listings/:id``` - Create New Listing  
* ```PATCH /api/listings/:id``` - Edit Listing   
* ```DELETE /api/listings/:id``` - Delete a Listing   

## reservations 
* ```GET /api/reservations/:id``` - Get a Reservation 
* ```POST /api/listings/:id```- Create New Reservation 
* ```PATCH /api/listings/:id``` - Edit a Reservation 
* ```DELETE /api/listings/:id``` - Delete a Listing 

## reviews 
* ```POST /api/reviews/``` - Create a Review 
* ```PATCH /api/reviews/:id``` - Edit a Review 
* ```DELETE /api/review/:id``` - Delete a Review


