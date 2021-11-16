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
* `GET /api/comment/:id` - returns a comment
* `POST /api/comment` - creates a comment
* `PATCH /api/comment/:id` - edit a comment
* `DELETE /api/comment/:id` - delete a comment
## friends
* `GET /api/friends` - return all friends of current user
* `GET /api/friends/:id` - return specific friend with relevant expenses (filtered by data/params)
* `DELETE /api/friends/:id` - remove the friend