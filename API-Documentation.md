# Authors

GET `https://cmput404-bettersocial.herokuapp.com/api/authors/?page=10&size=5`
- retrieve all profiles on the server paginated
    - `page`: how many pages
    - `size`: how big is a page

<hr>

GET `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/`
- retrieve the profile pointed to by `{AUTHOR_ID}`

POST `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/`
- Update profile
- **MUST BE LOGGED IN**

# Followers
GET `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/followers`
- get a list of authors who are their followers

<hr>

GET `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID}`
- TBA

PUT `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID}`
- TBA

DELETE `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID}`
- TBA

# Posts

GET `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/posts/{POST_ID}`
- TBA

POST `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/posts/{POST_ID}`
- TBA

PUT `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/posts/{POST_ID}`
- TBA

DELETE `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/posts/{POST_ID}`
- TBA

<hr>

GET `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/posts/`
- TBA

POST `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/posts/`
- TBA

# Comments
GET `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/posts/{POST_ID}/comments`
- TBA

POST `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/posts/{POST_ID}/comments`
- TBA


<hr>

GET `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/post/{POST_ID}/comments/{COMMENT_ID}`
- TBA


# Likes
GET `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/post/{POST_ID}/likes`
- TBA

GET `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/post/{POST_ID}/comments/{COMMENT_ID}/likes`
- TBA


# Liked
GET `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/liked`
- TBA

# Inbox
GET `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/inbox`
- TBA

POST `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/inbox`
- TBA

