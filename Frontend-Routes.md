## Organization for Frontend Components:

- `Root` 
  - `App` 
    - `Header`
    - `NavBar`
    - `SearchBar` 
    - [MainComponent]
    - `Footer`
 
## Frontend Routes: 

`/` (exact)
   - `SplashContent`
      - `Header`
      - `SearchBar` 
      - `NavBar`
          - `ProfileMenu`
             - `ProfileMenuIndex`
                - `ProfileMenuIndexItem`
                - if not logged in, right nav will have "Become a host" button and profile button will have Log In and Sign Up buttons 
                - if logged in, right nav will have "Switch to hosting" button and profile button will have menu including Trips, Wishlists, 
                    Manage Listings, Account, and Log Out
     - `Footer`


## if logged in: 

`/account-settings`  
   - `NavBar`
   - `AccountContent`
      - `AccountHeader`
      - `AccountIndex`
        - `AccountIndexItem`
      - `ProfileButton`

`/users/show/:id`
 - `NavBar`
 - `ProfileContent`
   - `ProfileHeader`
   - `ProfileSidebar`
     - `ProfileSidebarIndex`
       - `ProfileSidebarIndexItems`
   - `EditProfileButton`

`users/edit/:id`
 - `NavBar`
 - `EditProfileForm`

`/trips` 
 - `NavBar`
 - `BookingsIndex`
   - `BookingIndexItem`

`/wishlists` 
  - `NavBar`
  - `WishlistIndex`
    - `WishlistIndexItem`

`/listings` 
 - `NavBar`
 - `ListingNavBar`
   - `ListingLeftNavBarIndex`
      - `ListingLeftNavBarIndexItem`
   - `ListingRightNavBarIndex`
       - `ListingRightNavBarIndexItem`
 - `ListingIndex`
   - `ListingIndexItem` 


`/listings/:city` (view listing index filtered by location)
 - `NavBar`
 - `ListingNavBar`
   - `ListingLeftNavBarIndex`
      - `ListingLeftNavBarIndexItem`
   - `ListingRightNavBarIndex`
       - `ListingRightNavBarIndexItem`
 - `FilteredListingIndex` 
   - `FilteredListingIndexItem`


`/listings/show/:id` (to view a specific listing)
 - `NavBar`
 - `ListingShow`
   - `ListingPhotosIndex`
     - `ListingPhotoIndexItem`
   - `CheckAvailForm`
   - `BedroomIndex`
      - `BedroomIndexItem`
   - `AmenitiesIndex`
      - `AmenitiesIndexItem`
   - `Host`

## Modals 

- Signup (email modal, finish signing up modal (with form))
- Login (email modal, password modal)