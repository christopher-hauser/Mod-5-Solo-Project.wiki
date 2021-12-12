# API Routes

## Users
  * A user can signup with a new account.
    * ``` POST /users```

## Session
  * A user can sign in with an account they have created.
    * ``` POST /session```
  * A user can logout, removing them from the current session.
    * ``` DELETE /session```
  * A user's session can be restored if they navigated away from the page without logging out.
    * ``` GET /session```

## Spots
  * Users can host their spot by submitting a form.
    * ``` POST /spots```
  * All users, whether or not they are logged in, can view available spots.
    * ``` GET /spots```
  * All users, whether or not they are logged in, can view the information for individual spots.
    * ``` GET /spots/:id```
  * Logged in users who are hosting a spot can update that spots information.
    * ``` PUT /spots/:id```
  * Logged in users who are hosting a spot can delete that spot.
    * ``` DELETE /spots/:id```

## Bookings
  * Logged in users can book spots by submitting a form on that spot's page.
    * ``` POST /bookings```
  * Logged in users can view all of their bookings.
    * ``` GET /bookings/users/:id```
  * Logged in users can cancel one of their bookings.
    * ``` DELETE /bookings/:id```


