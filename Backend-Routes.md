# HTML

* `GET /` - `StaticPagesController#FrontendIndex`

# API Endpoints

### [Users](https://github.com/junjason/Facebook_Clone/wiki/Backend-Routes#Users)
* `GET /api/users` - gets user information
* `POST /api/users` - signs up user

### [Session](https://github.com/junjason/Facebook_Clone/wiki/Backend-Routes#Session)
* `GET /api/session` - restore session
* `POST /api/session` - signs in user
* `DELETE /api/session` - signs out user

### [Posts](https://github.com/junjason/Facebook_Clone/wiki/Backend-Routes#Posts)
* `POST /api/posts` - creates new post
* `GET /api/posts` - gets all posts related to user (based on query or data)
* `GET /api/posts/:id` - gets post with id of :id
* `PATCH /api/posts/:id` - updates post with id of :id
* `DELETE /api/posts/:id` - deletes posts with id of :id

### [Comments](https://github.com/junjason/Facebook_Clone/wiki/Backend-Routes#Comments)
* `POST /api/comments` - creates new comment
* `GET /api/comments` - gets all comments related to post/comment (based on query or data)
* `GET /api/comments/:id` - gets comment with id of :id
* `PATCH /api/posts/:id` - updates comment with id of :id
* `DELETE /api/posts/:id` - deletes comment with id of :id

### [Likes](https://github.com/junjason/Facebook_Clone/wiki/Backend-Routes#Likes)
* `POST /api/comments` - creates new like
* `DELETE /api/posts/:id` - deletes like with id of :id
