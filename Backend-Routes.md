# Html
* GET
*/StaticPagesController#root

#Session
* POST
*/api/session 
**login
* DELETE
* /api/session
** logout

#Users
* POST
* /api/users
** Create user

#Show
* GET
* /api/shows
** Return info of shows filtered
* GET
* /api/shows/:id
** Returns a Shows page

#Booking

POST
* /api/show_id/booking
** Create a new booking
* DELETE
* /api/show_id/booking
** Delete a booking

#Review

GET
/api/show_id/reviews
reviews
GET
/api/show_id/:id
Show 1 review
POST
/api/show_id/reviews


Post a review
* PATCH
* /api/show_id/reviews/:id
** Edit a review
* DELETE
* /api/show_id/reviews
** Remove a review

#Favorite
* POST
* /api/:user_id/favorites
** Add a new favorite
* DELETE
* /api/:user_id/favorites
** Remove favorite

