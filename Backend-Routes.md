# HTML
* `GET / StaticPagesController#root`
# API Endpoints
## users
* `POST /api/users` - sign up
## session
* `POST /api/session` - log in
* `DELETE /api/session` - log out
## expense
* `GET /api/expense` - returns all expenses 
* `GET /api/expense/:id` - returns selected expense
* `POST /api/expense` - creates an expense
* `PATCH /api/expense/:id` - edit an expense
* `DELETE /api/expense/:id` - remove an expense
## comment
* `GET /api/expense/:id/comment/:id` - returns a comment
* `POST /api/expense/:id/comment` - creates a comment
* `PATCH /api/expense/:id/comment/:id` - edit a comment
* `DELETE /api/expense/:id/comment/:id` - delete a comment
## friends
* `GET /api/friends` - return all friends
* `GET /api/friends/:id` - return the friend with relevant expenses (filtered by data/params)
* `DELETE /api/friends/:id` - remove the friend