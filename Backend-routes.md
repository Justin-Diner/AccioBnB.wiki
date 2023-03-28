# Backend Routes

All backend routes are nested within an api namespace. 

## session
* ``` POST /api/session ``` - Log In   
* ``` DELETE /api/session ``` - Log Out
## users
* ```GET /api/users/:id``` - Retrieve Users Profile Information   
* ```POST /api/users``` - Create New Account   
* ```PATCH /api/users/:id``` - Edit Users Profile Information     
* ```DELETE /api/users/:id``` - Delete A User Profile   

## listings
* ```GET /api/listings``` - Get All Listings  
* ```GET /api/listings/:id``` - Get Individual Listing  
* ```POST /api/listings/:id``` - Create New Listing  
* ```PATCH /api/listings/:id``` - Edit Listing   
* ```DELETE /api/listings/:id``` - Delete A Listing   

## reservations 
* ```GET /api/reservations``` - Get All Reservations 
* ```GET /api/reservations/:id``` - Get A Reservation 
* ```POST /api/listings/:id```- Create New Reservation 
* ```PATCH /api/listings/:id``` - Edit A Reservation 
* ```DELETE /api/listings/:id``` - Delete A Listing 

## reviews 
