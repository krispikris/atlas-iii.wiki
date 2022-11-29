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