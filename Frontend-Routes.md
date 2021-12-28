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


## if logged in: 

`/account-settings`  
   - `AccountContent`
      - `AccountHeader`
      - `AccountIndex`
        - `AccountIndexItem`
      - `ProfileButton`

`/users/show/:id`
 - `ProfileContent`
   - `ProfileHeader`
   - `ProfileSidebar`
     - `ProfileSidebarIndex`
       - `ProfileSidebarIndexItems`
   - `EditProfileButton`

`users/edit/:id`
 - `EditProfileForm`

`/trips` 
 - `BookingsIndex`
   - `BookingIndexItem`

`/wishlists` 
  - `WishlistIndex`
    - `WishlistIndexItem`

`/listings` 
 - `ListingNavBar`
   - `ListingLeftNavBarIndex`
      - `ListingLeftNavBarIndexItem`
   - `ListingRightNavBarIndex`
       - `ListingRightNavBarIndexItem`
 - `ListingIndex`
   - `ListingIndexItem` 

`/listings/:city` (view listing index filtered by location)
 - `ListingNavBar`
   - `ListingLeftNavBarIndex`
      - `ListingLeftNavBarIndexItem`
   - `ListingRightNavBarIndex`
       - `ListingRightNavBarIndexItem`
 - `FilteredListingIndex` 
   - `FilteredListingIndexItem`

`/listings/show/:id` (to view a specific listing)
 - `ListingShow`
   - `ListingPhotosIndex`
     - `ListingPhotoIndexItem`
   - `CheckAvailForm`
   - `BedroomIndex`
      - `BedroomIndexItem`
   - `AmenitiesIndex`
      - `AmenitiesIndexItem`

## Modals 

- Signup (email modal, finish signing up modal (with form))
- Login (email modal, password modal)