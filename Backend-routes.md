# Backend Routes

All backend routes are nested within an api namespace. 

## session
* ``` POST /api/session ``` - Log In   
* ``` DELETE /api/session ``` - Log Out
## users
* ```POST /api/users``` - Create New Account   
* ```GET /api/users/:id``` - Retrieve Users Profile Information   
* ```PATCH /api/users/:id``` - Edit Users Profile Information     
* ```DELETE /api/users/:id``` - Delete User Profile   

## listings
* ```GET /api/listings``` - Get All Listings  
* ```GET /api/listings/:id``` - Get Individual Listing  
* ```POST /api/listings/:id``` - Create New Listing  
* ```PATCH /api/listings/:id``` - Edit Listing   
* ```DELETE /api/listings/:id``` - Delete Listing   

## reservations 
## reviews 
