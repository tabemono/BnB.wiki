## HTML
* GET / StaticPagesController#root

***
## API END POINTS
* GET /api/users - returns the user information of displayed spots and for the User Search feature
* GET /api/users/:user_id - user's show page (profile)
* POST /api/users - sign up

***
## SESSION
* POST /api/session - log in
* DELETE /api/session - log out

***
## SPOTS/NAME MIGHT CHANGE
* GET /api/spots - returns list of spots
* GET /api/spots/:id - returns spot page

***
## BOOKINGS/RESERVATIONS

* GET /api/user/bookings - show bookings of a user
* GET /api/user/bookings/:id - show specific booking
* DELETE /api/user/bookings/:id - cancel a booking
* POST /user/api/spots - hosts/create a spot
* PATCH /user/api/spots/:id - edits a spot

***
## REVIEWS
* GET /api/spots/:spot_id/reviews - returns reviews of spot
* POST /api/spots/:spot_id - creates review
