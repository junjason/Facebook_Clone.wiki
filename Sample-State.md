```js
{
  entities: {
	users: {
		1: {
		  id: 1, 
		  firstName: Jason,
		  lastName: Jun,
		  email: 'jasonjun@gmail.com',
		  birthday: '01/01/1990',
		  gender: 'Male',
		  friends: [2,3]
		}, 
		2: {
		  id: 2, 
		  firstName: Alex,
		  lastName: Lee,
		  email: 'jasonlee@gmail.com',
		  birthday: '12/01/1997',
		  gender: 'Male',
		  friends: [1]
		},
		3: {
		  id: 3, 
		  firstName: Emily,
		  lastName: Kim,
		  email: 'ekim00@gmail.com',
		  birthday: '07/12/1990',
		  gender: 'Female',
		  friends: [1]
		}, 
	},
	friendConnections: {
		1: {
		  id: 1,
		  userId: 1,
		  friendId: 2
		},
		2: {
		  id: 2,
		  userId: 1,
		  friendId: 3
		},
		3: {
		  id: 3,
		  userId: 2,
		  friendId: 1
		},
		4: {
		  id: 4
		  userId: 3,
		  friendId: 1
		}
	},
	posts: {
		1: {
		  id: 1,
		  body: 'This is my first post',
		  authorId: 1,
		  userWallId: 1,
		  likes: [2],
		  comments: [1,3]
		},
		2: {
		  id: 2,
		  body: 'Hi Jason!',
		  authorId: 2,
		  userWallId: 1,
		  likes: [1],
		  comments: [2]
		}
	},
	comments: {
		1: {
		  id: 1,
		  body: 'Nice post!',
		  commenterId: 3,
		  parentCommentId: '',
		  postId: 1, 
		  likes: [],
                  comments: []
		},
		2: {
		  id: 2,
		  body: 'Hi Alex!',
		  commenterId: 1,
		  parentCommentId: '',
		  postId: 2,
		  likes: [3],
                  comments: []
		},
                3: {
		  id: 3,
		  body: 'Welcome to Facebook',
		  commenterId: 2,
		  parentCommentId: '',
		  postId: 1, 
		  likes: [],
                  comments: []
		}
	},
	likes: {
		1: {
		  id: 1,
		  likeableId: 1,
		  likeableType: 'Posts',
		  likerId: 1
		},
		2: {
		  id: 2,
		  likeableId: 2,
		  likeableType: 'Posts',
		  likerId: 3
		},
		3: {
		  id: 3,
		  likeableId: 2,
		  likeableType: 'Comments',
		  likerId: 2
		}
	}
  },
  session: {
        user: {
		id: 1, 
		firstName: Jason,
		lastName: Jun,
		email: 'jasonjun@gmail.com',
		birthday: '01/01/1990',
		sex: 'Male',
		friends: [2,3]
	}
  },
  ui: {
	modalOpen: true
  },
  errors: {
	userErrors: [],
	sessionErrors: [],
	postErrors: []
  }
}
```