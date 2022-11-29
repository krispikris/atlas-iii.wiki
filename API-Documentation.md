# USER AUTHORIZATION
## All endpoints that require authorization
* Request: Endpoints that require proper authorization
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
Returns the information of the current user (logged-in user)
* Require Authentication: True
* Request
  * Method: GET
  * URL: /api/session
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
       "id": 1,
       "username": "johnsmith",
       "firstName": "John",
       "lastName": "Smith",
       "email": "john.smith@gmail.com",
       "bio": "Hello, my name is John Smith",
       "profilePhoto": "http://photo.url"
    }
    ```

## Log In 
Logs in a current user with valid credentials and returns the current user's information.
* Require Authentication: False
* Request
  * Method: POST
  * URL: /api/session
  * Headers:
    * Content-Type: application/json
    * Body:

      ```json
      {
        "username": "johnsmith",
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
       "username": "johnsmith",
       "firstName": "John",
       "lastName": "Smith",
       "email": "john.smith@gmail.com",
       "bio": "Hello, my name is John Smith",
       "profilePhoto": "http://photo.url"
       "token": ""
    }
    ```
* Error Response: Invalid Credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
    * Body:

      ```json
      {
        "message": "Invalid Credentials",
        "statusCode": 401 
      }
      ```
* Error Response: Body Validation Errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
    * Body:

      ```json
      {
        "message": "Validation Error",
        "statusCode": 400,
        "errors": {
          "username": "Username is required",
          "password": "Password is required"
        }
      }
      ```

## Sign Up
Creates a new user, logs them in as the current user, and returns the current user's information.
* Require Authentication: False
* Request
  * Method: POST
  * URL: /api/users
  * Headers:
    * Content-Type: application/json
    * Body:

      ```json
      {
       "username": "johnsmith",
       "firstName": "John",
       "lastName": "Smith",
       "email": "john.smith@gmail.com",
       "bio": "Hello, my name is John Smith",
       "profilePhoto": "http://photo.url",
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
       "username": "johnsmith",
       "firstName": "John",
       "lastName": "Smith",
       "email": "john.smith@gmail.com",
       "bio": "Hello, my name is John Smith",
       "profilePhoto": "http://photo.url"
       "token": ""
    }
    ```
* Error Response: User already exists (with same username or email)
  * Status Code: 403
  * Headers:
    * Content-Type: application/JSON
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
* Error Response: Body Validation Errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
    * Body:

      ```json
      {
        "message": "Validation Error",
        "statusCode": 400,
        "errors": {
          "username": "Invalid Username.",
          "firstName": "First Name is required"
          "lastName": "Last Name is required"
          "email": "Invalid Email.",
        }
      }
      ```

# POSTS
## Get All Posts
Returns all posts.
* Require Authentication: True
* Request
  * Method: GET
  * URL: /api/session
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Posts": [
        {
          "id": 1,
          "userId": 1,
          "photo": "http://photo.url",
          "title": "Chasing Sunsets",
          "location": "City, State",
          "description": "The colors were breathtaking.",
          "tips": "1/500 | f/5.6 | 100",
          "createdAt": "2020-01-01 20:39:36"
          "updatedAt": "2022-10-10 18:42:30"
        }
      ]
    }
    ```

## Get All Posts uploaded by the Current User
Returns all posts owned by the current user (post.user_id == current_user.id)
* Require Authentication: True
* Request
  * Method: GET
  * URL: /api/posts/current
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Posts": [
        {
          "id": 1,
          "userId": 1,
          "photo": "http://photo.url",
          "title": "Chasing Sunsets",
          "location": "City, State",
          "description": "The colors were breathtaking.",
          "tips": "1/500 | f/5.6 | 100",
          "createdAt": "2020-01-01 20:39:36"
          "updatedAt": "2022-10-10 18:42:30"
        }
      ]
    }
    ```

## Get Post Details by ID (:postId)
Returns the details of a photo specified by its ID
* Require Authentication: False
* Request
  * Method: GET
  * URL: /api/posts/:postId
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Posts": [
        {
          "id": 1,
          "userId": 1,
          "photo": "http://photo.url",
          "title": "Chasing Sunsets",
          "location": "City, State",
          "description": "The colors were breathtaking.",
          "tips": "1/500 | f/5.6 | 100",
          "createdAt": "2020-01-01 20:39:36"
          "updatedAt": "2022-10-10 18:42:30"
          "Comments": [
            {
              "commentId": 1,
              "userId": 2,
              "comment": "Wow! What a fantastic view."
            }
          ]
    }
    ```
* Error Response: Couldn't find Post with the specified ID
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
    * Body:

      ```json
      {
        "message": "Post could not be found.",
        "statusCode": 404
      }
      ```

## Create a Post
Creates Post and redirects to '/posts/:postId'
* Require Authentication: False
* Request
  * Method: POST
  * URL: /api/posts
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
     "photo": "http://photo.url",
     "title": "Chasing Sunsets",
     "location": "City, State",
     "description": "The colors were breathtaking.",
     "tips": "1/500 | f/5.6 | 100",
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
      "userId": 1,
      "photo": "http://photo.url",
      "title": "Chasing Sunsets",
      "location": "City, State",
      "description": "The colors were breathtaking.",
      "tips": "1/500 | f/5.6 | 100",
      "createdAt": "2020-01-01 20:39:36"
    }
    ```
* Error Response: Body Validation Errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
    * Body:

      ```json
      {
        "message": "Validation Error",
        "statusCode": 400,
        "errors": {
          "photo": "Photo URL is required.",
          "title": "Title is required"
          "location": "Location is required"
        }
      }
