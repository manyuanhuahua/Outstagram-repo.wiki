## API Documentation

## All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

## All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

## Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/session/currentUser
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith"
    }
    ```

## Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/session
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "token": ""
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Email is required",
        "password": "Password is required"
      }
    }
    ```

## Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/users
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "username": "JohnSmith",
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "username": "JohnSmith",
      "email": "john.smith@gmail.com",
      "token": ""
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* Error response: User already exists with the specified username
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "username": "User with that username already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```

## Get all your posts

Returns all the posts.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/posts/user/session
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Posts":{
        "1": {
       "id": 1,
       "user_id": 1,
       "image_url": "url1", 
       "description": "first post",
       "total_comments":30,
       "total_likes":20,
       "likes_status": true,
       "user": {
           "profile_image": "url",
           "username": "user1",
        },
       "created_at": "2022-08-18 10:10:10",
        }
      }
    }
    ```

## Get all posts of a user

Returns all the posts of a user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/posts/user/:id
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Posts":{
        "1": {
       "id": 1,
       "user_id": 1,
       "image_url": "url1", 
       "description": "first post",
       "total_comments":30,
       "total_likes":20,
       "likes_status": true,
       "user": {
           "profile_image": "url",
           "username": "user1",
        },
       "created_at": "2022-08-18 10:10:10",
        }
      }
    }
    ```



## Get details of a Post from an id

Returns the details of a post specified by its id.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/posts/:postId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     {
       "id": 1,
       "user_id": 1,
       "image_url": "url1", 
       "description": "first post",
       "total_comments":30,
       "total_likes":20,
       "likes_status": true,
       "user": {
           "profile_image": "url",
           "username": "user1",
        },
       "created_at": "2022-08-18 10:10:10",
      }            
    ```

* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post couldn't be found",
      "statusCode": 404
    }
    ```

## Create a Post

Creates and returns a new post.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/posts/new
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "description": "A description about the post.",
      "image_url": "url1", 
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
       "id": 1,
       "user_id": 1,
       "image_url": "url1", 
       "description": "first post",
       "total_comments":0,
       "total_likes":0,
       "likes_status": false,
       "user": {
           "profile_image": "url",
           "username": "user1",
        },
       "created_at": "2022-08-18 10:10:10",
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      
      "errors": ["image is required"]
    }
    ```



## Edit a Post

Updates and returns an existing post.

* Require Authentication: true
* Require proper authorization: Post must belong to the current user
* Request
  * Method: PUT
  * URL: /api/posts/:postId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "description": "A description about the post.",
      
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
       "id": 1,
       "user_id": 1,
       "image_url": "url1", 
       "description": "first post",
       "total_comments":0,
       "total_likes":0,
       "likes_status": false,
       "user": {
           "profile_image": "url",
           "username": "user1",
        },
       "created_at": "2022-08-18 10:10:10",
     }
    ```


    ```

* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": ["Post couldn't be found"],
      
    }
    ```

## Delete a Post

Deletes an existing post.

* Require Authentication: true
* Require proper authorization: Post must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/posts/:postId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200 
    }
    ```

* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": ["Post couldn't be found"],
    }
    ```

## Get all Comments for a specifical post

Returns all the comments from a specified post.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/posts/:postId/comments
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Comments": [
        {
           "id": 1,
           "userId": 1,
           "postId": 1,
           "user": {
             "profileImage": "url",
             "username": "user1"
           },
           "content": "contents",
           "likeStatus": true,
           "totalLikes": 20,
           "createdAt": "2022-08-18 10:10:10",
        }
      ]
    }
    ```





## Create an Comment

Creates and returns a new comment.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/posts/:postId/comments/new
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
     "content" : "comments"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
           "id": 1,
           "post_user_id": 1,
           "comment_user": {
             "profile_image": "url",
             "username": "user1"
           },
           "content": "contents",
           "like_status": true,
           "total_likes": 20,
           "created_at": "2022-08-18 10:10:10",
        }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "content": "Content is required"
      }
    }
    ```

## Edit an Comment

Updates and returns an existing comment.

* Require Authentication: true
* Require proper authorization: Comment must belong to the current user
* Request
  * Method: PUT
  * URL: /api/posts/:postId/comments/:commentId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "content": "contents"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
         {
           "id": 1,
           "post_user_id": 1,
           "comment_user": {
             "profile_image": "url",
             "username": "user1"
           },
           "content": "contents",
           "like_status": true,
           "total_likes": 20,
           "created_at": "2022-08-18 10:10:10",
        }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "content": "Content is required"
      }
    }
    ```

* Error response: Couldn't find an Comment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Comment couldn't be found",
      "statusCode": 404
    }
    ```

## Delete an Comment

Deletes an existing Comment.

* Require Authentication: true
* Require proper authorization: Comment must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/posts/:postId/comments/:commentId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200 
    }
    ```

* Error response: Couldn't find an Comment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Comment couldn't be found",
      "statusCode": 404
    }
    ```

## Get all likes of your specified post

Returns all the likes that belong to a post specified by id.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/posts/:postId/likes
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Likes": {
      user_id1: {
         username:,
         fullname:,
         profileImag:,
      },
       user_id1: {
         username:,
         fullname:,
         profileImag:,
         }
       }
    }
    ```

* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post couldn't be found",
      "statusCode": 404
    }
    ```

## Update the like status for a specified post

update the like status of a specified post. If you already liked the post, it will unlike it. If not, it will like it.

* Require Authentication: true
* Request
  * Method: PUT
  * URL: /api/posts/:postId/likes
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "like_status": true/false
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "postId": 1,
      "total_likes": 20,
      "like_status": 1,
    }
    ```



* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post couldn't be found",
      "statusCode": 404
    }
    ```

## Get all likes of your specified comment

Returns all the likes that belong to a comment specified by id.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/posts/:postId/comments/:commentId/likes
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Likes": {
      user_id1: {
         username:,
         fullname:,
         profileImag:,
      },
       user_id1: {
         username:,
         fullname:,
         profileImag:,
         }
       }
    }
    ```

* Error response: Couldn't find a post with the specified id and Couldn't find a comment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "post": "Post couldn't be found",
      "comment": "Comment couldn't be found",
      "statusCode": 404
    }
    ```

## Update the like status for a specified comment

update the like status of a specified comment. If you already liked the comment, it will unlike it. If not, it will like it.

* Require Authentication: true
* Request
  * Method: PUT
  * URL: /api/posts/:postId/comments/:commentId/likes
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "like_status": true/false
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "commentId": 1,
      "total_likes": 20,
      "like_status": true/false,
    }
    ```



* Error response: Couldn't find a comment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Comment couldn't be found",
      "statusCode": 404
    }
    ```

## Get all the users you can follow

Returns a list of all the users excluded yourself.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/followers
  * Body: none

 Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Followers": {
          1: {
             "id": 1,
             "username": "user1", 
             "userprofile": "profile",
          }
      }
    }
    ```

## Update the following status for yourself with another user

update the following status for yourself with another user. If you already followed the other user, it will unfollowed it. If not, it will follow it.

* Require Authentication: true
* Request
  * Method: PUT
  * URL: /api/followers
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "followerId": 1
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "followerId": 2,
      "followeringId": 3
      "total_followers": 20,    
    }
    ```



