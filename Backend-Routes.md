# HTML

* `GET /` - `StaticPagesController#FrontendIndex`

# API Endpoints

### [Users](https://github.com/junjason/Facebook_Clone/wiki/Backend-Routes#Users)
* `GET /api/users/:id` - gets user information for user with id of :id 
* `GET /api/users` - gets all users
* `POST /api/users` - signs up user

### [Session](https://github.com/junjason/Facebook_Clone/wiki/Backend-Routes#Session)
* `GET /api/session` - restore session
* `POST /api/session` - signs in user
* `DELETE /api/session` - signs out user

### [Friends](https://github.com/junjason/Facebook_Clone/wiki/Backend-Routes#Friends)
* `POST /api/friends` - creates new friend connection
* `DELETE /api/friends/:id` - deletes friend connection with id of :id

### [Posts](https://github.com/junjason/Facebook_Clone/wiki/Backend-Routes#Posts)
* `POST /api/posts` - creates new post
* `GET /api/posts` - gets all posts related to user (based on query or data)
* `PATCH /api/posts/:id` - updates post with id of :id
* `DELETE /api/posts/:id` - deletes posts with id of :id

### [Comments](https://github.com/junjason/Facebook_Clone/wiki/Backend-Routes#Comments)
* `POST /api/comments` - creates new comment
* `PATCH /api/posts/:id` - updates comment with id of :id
* `DELETE /api/posts/:id` - deletes comment with id of :id

### [Likes](https://github.com/junjason/Facebook_Clone/wiki/Backend-Routes#Likes)
* `POST /api/comments` - creates new like
* `DELETE /api/posts/:id` - deletes like with id of :id
