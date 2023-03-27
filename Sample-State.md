```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                email: 'steve@gmail.com',
            },
            2: {
                id: 2,
                email: 'paalz@gmail.com',
            }
        }
        listings: {
            5: {
                id: 5,
                listerId: 1,
                address: "100 N 1st Street"
                unitNumber: "4A",
                city: "New York",
                state: "NY",
                zipcode: "10001",
                price: 1000000,
                home_type: "apartment",
                num_beds: 2,
                num_baths: 1.5,
                square_feet: 1000,
                saleType: "sale",
                description: "lovely east village apartment for sale"
            },
            7: {
                id: 7,
                listerId: 2,
                address: "25 5th Ave"
                city: "Queens",
                state: "NY",
                zipcode: "10030",
                price: 6000,
                homeType: "house",
                numBeds: 3,
                numBaths: 2,
                squareFeet: 1500,
                saleType: "rent",
                description: "house for rent in Queens"
            }
        }
        favorites: {
            1: {
                id: 1,
                user_id: 1,
                listing_id: 7
            },
            2: {
                id: 2,
                user_id: 2,
                listing_id: 7
            }
        }
    }
    ui: {
        loading: true/false,
        modal: true/false
      },
      errors: {
        login: ["Incorrect username/password combination"],
        listingsForm: ["Address cannot be blank"],
      },
      session: { currentUserId: 25 }
}
```