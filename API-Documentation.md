## Collections

1. Create:

** a logged in user defaults to having a collection of 0, so collection is created on the spot?

2. Read:

** a logged-in user can access their collection when they visit their landing page.

    + GET '/api/users/:id/collection

3. Update: 

** a logged-in user can add to their collection by "supporting" an album/tour.  

    + PUT '/api/users/:id/collection

4. Delete:

** //Can a user delete an album from collection?  Seems unnecessary.  Hide functionality is available on BCAMP.  

## Follows

1. Create: 

** a logged-in user can follow an artist
     
     + POST (SHOULD THIS BE PUT) '/api/users/:id/follows

2. Read: 

     + GET '/api/users/:id/follows

3. Update: 

     + See the item 1. Not sure if better to be a post or a put

4. Delete

     + DELETE '/api/users/:id/follows/:followsid


