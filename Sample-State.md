### Sample State

     ````{
          entities: {
              users: {
                   1: {

                      id: 1, 
                      email: "email@email.com", 
                      first_name: "John", 
                      last_name: "Doe", 
                       }
                    },
              listings: {
                      1: {
                         id: 1, 
                         title: "Townhouse on a Lake", 
                         about: "This beautiful newly renovated townhouse overlooks the lake", 
                         host_id: 1, 
                         city: "Lake Tahoe", 
                         state: "California", 
                         zip_code: 96155, 
                         pets_allowed: true, 
                         num_beds: 5
                     }
                 }, 
                 bookings: {
                     1: {
                         id: 1, 
                         listing_id: 1, 
                         user_id: 5, 
                         start_date: '01/30/2022',
                         end_date: '02/15/2022',
                         price: 1588,
                         num_adults: 2,
                         num_children: 1,
                         num_infants: 0,
                         num_pets: 1
                     }
                 },
                 wishlist: {
                     1: {
                         id: 1,
                         user_id: 5,
                         listing_id: 1
                     }
                 }
             },
             ui: {
                 modal: 'Login or Sign Up' //two modals, one for email and one for password, if no account with that email sign up form modal                            appears 
             },
             session: {
                 currentUserId: 5, 
                 currentUserBookings: [1], 
                 currentUserWishlist: 1
             }, 
             errors: {
                 login: ['Email is required', 'Password is required']
             }
         }