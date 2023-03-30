```js 
{
  entities: {
    users: {
      1: {
        id: 1, 
	firstName: "Harry",
	lastName: "Potter", 
	email: "HarryPotter@gmail.com", 
	listings: [],
	reservations:[1], 
	guestReservations: []		
       }, 
      2: {
	id: 2, 
	firstName: "Ronald",
	lastName: "Weasley",`
	email: "RWeasley@gmail.com", 
	listings: [1], 
	reservations: [1],
	guestReservations: [1]
       }
     },
    listings: {
      3: {
         id: 1, 
	 hostId: 2,
	 streetAddress: "12345 Burrow Drive", 
	 zipCode: "33876", 
	 city: "New York",
	 state: "New York",  
	 country: "USA", 
	 propertyType: "house", 
	 maxGuests: 10, 
	 nightlyPrice: 1000, 
	 cleaningFee: 100, 
	 description: "The Burrow is the hoe of the weasleys. It is a comfortable and great stay.", 
	 numBathrooms: 2, 
	 numBedrooms: 6,
	 numBeds: 9,
	 lat: 40.71, 
	 long: 74.00
	}
     },
    reservations: {
      1: {
	id: 1, 
        userId: 2, 
	listingId: 1, 
	numGuests: 9, 
	checkIn: 2023-03-27, 
        checkOut: 2023-03-30, 
	totalPrice: 3300
	}
      }, 
    reviews: {
      1: {
	id: 1, 
	listingId: 1, 
	userId: 1, 
	description: "My stay at the Burrow was amazing. It felt like home.",
	cleanliness: 4, 
	accuracy: 5, 
	communication: 3, 
	location: 2, 
	checkIn: 5,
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
      ListingForm: ["Body cannot be blank"],
     },
     session: { currentUserId: 1 }
}
```