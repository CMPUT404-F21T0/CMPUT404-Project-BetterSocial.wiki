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
- Checks if the foreign author is a follower

PUT `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID}`
- Adds foreign author to follower of author
- **MUST BE LOGGED IN**

DELETE `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID}`
- Removes foreign author from follower of author

# Posts

GET `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/posts/{POST_ID}`
- Get the public post with `POST_ID` by the author with `AUTHOR_ID`

POST `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/posts/{POST_ID}`
- Update the post with `POST_ID` by the author with `AUTHOR_ID`
- **MUST BE LOGGED IN**

PUT `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/posts/{POST_ID}`
- Creates a post with `POST_ID` under the authorship of an author with `AUTHOR_ID`

DELETE `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/posts/{POST_ID}`
- Deletes the post with `POST_ID` created by author with `AUTHOR_ID`

<hr>

## POSTS INTERNAL USE ENDPOINTS

GET `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/posts/`
- Gets all posts made by author with `AUTHOR_ID`

POST `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/posts/`
- Creates a post by author with `AUTHOR_ID`

GET `https://cmput404-bettersocial.herokuapp.com/api/remote-posts`
- Gets remote posts only

GET `https://cmput404-bettersocial.herokuapp.com/api/posts`
- Gets all the local posts in the database

# Comments
GET `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/posts/{POST_ID}/comments`
- Gets the comments of the post with `POST_ID` made by author with `AUTHOR_ID`

POST `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/posts/{POST_ID}/comments`
- Posting an object with `"type": "comment"` will add the comment to the post with `POST_ID` by author with `AUTHOR_ID`


<hr>

GET `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/post/{POST_ID}/comments/{COMMENT_ID}`
- Gets the comment with `COMMENT_ID` on the post with `POST_ID` (post created by author with `AUTHOR_ID`)


# Likes
GET `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/post/{POST_ID}/likes`
- Gets list of likes from other authors on a post with `POST_ID` made by author with `AUTHOR_ID`

GET `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/post/{POST_ID}/comments/{COMMENT_ID}/likes`
- Gets list of likes from other authors on a comment with `COMMENT_ID` for a post with `POST_ID` (post created by author with `AUTHOR_ID`)


# Liked
GET `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/liked`
- Gets list of likes from author with `AUTHOR_ID`

# Inbox
GET `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/inbox`
- Gets  list of posts sent to author with `AUTHOR_ID`
- **MUST BE LOGGED IN**

POST `https://cmput404-bettersocial.herokuapp.com/api/author/{AUTHOR_ID}/inbox`
- Sends a post to the author with `AUTHOR_ID`'s inbox

