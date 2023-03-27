```js 
{
  entities: {
    users: {
      1: {
        id: 1, 
	first_name: "Harry",
	last_name: "Potter", 
	email: "HarryPotter@gmail.com", 
	listings: [],
	reservations:[1], 
	guest_reservations: []		
       }, 
      2: {
`	id: 2, `
	`first_name: "Ronald",`
	`last_name: "Weasley",`
	`email: "RWeasley@gmail.com", `
	`listings: [1], `
	`reservations: [1],`
	`guest_reservations: [1]`
       `}`
     },
    listings: {
      3: {
         id: 1, 
	 host_id: 2,
	 street_address: "12345 Burrow Drive", 
	 zip_code: "33876", 
	 city: "New York",
	 state: "New York",  
	 country: "USA", 
	 property_type: "house", 
	 max_guests: 10, 
	 nightly_price: 1000, 
	 cleaning_fee: 100, 
	 description: "The Burrow is the hoe of the weasleys. It is a comfortable and great stay.", 
	 num_bathrooms: 2, 
	 num_bedrooms: 6,
	 num_beds: 9,
	 lat: 40.71, 
	 long: 74.00
	}
      },
    reservations: {
	1: {
	  id: 1, 
	  user_id: 2, 
	  listing_id: 1, 
	  num_guests: 9, 
	  check_in: 2023-03-27, 
          check_out: 2023-03-30, 
	  total_price: 3300
	}
       }, 
    reviews: {
	 1: {
	   id: 1, 
	   listing_id: 1, 
	   user_id: 1, 
	   description: "My stay at the Burrow was amazing. It felt like home.",
	   cleanliness: 4, 
	   accuracy: 5, 
	   communication: 3, 
	   location: 2, 
	   check_in: 5,
	   value: 5
	  }
         }
      }, 
    ui: {
      loading: true/false,
      modal: true/false
    },
    errors: {
      login: ["Incorrect username/password combination"],
      chirpForm: ["Chirp body cannot be blank"],
     },
     session: { currentUserId: 1 }
}
```