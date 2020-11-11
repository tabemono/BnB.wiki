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
* POST /api/spots - creates a spot
* PATCH /api/spots/:id - edit a spot

***
## REVIEWS
* GET /api/spots/:spot_id/reviews - returns reviews of spot
* POST /api/spots/:spot_id - creates review
