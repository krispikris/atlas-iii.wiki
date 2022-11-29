# User Stories

## Users
### Sign Up

* An unregistered and unauthorized user can sign up and make an atlas accout via a "Sign Up" button on the navigation bar. The button will redirect the client to the Sign Up Modal.
  * `/signup` modal:
    * Prompted to enter a new username, first/last name, email, brief bio, profile photo as image URL, and password.
    * Atlas will log the client in, upon successful completion of the signup form and redirect the client to `/discover`.
  * Invalid data on the sign-up form:
    * Atlas will inform the client of the validations they failed to pass. The form will repopulate with valid entries (except the password). 

### Login
### Create
* An unregistered and unauthorized user can log in to an existing atlas account via a "Log In" button on the navigation bar. The button will redirect the client to the Login Modal.
  * `/login` modal:
    * Prompted to enter my username and password
    * Atlas will log the client in, upon successful completion of the login form and redirect the client to `/discover`.
  * Invalid data on the sign-up form:
    * Atlas will inform the client of the validations they failed to pass. The form will repopulate with valid entries (except the password). 


### Read
* `/users/:userId` will display all posts of specific user

### Update | Delete
* In the hamburger profile in the nav bar, the current user can update/delete info current user.

### Demo User

* An unregistered and unauthorized user can log in to "Demo User" account by selecting the "Demo User" Button located inside the signup and login modals. It will allow guests to visit the site as a guest without signing up or logging in.
  * When I'm on either the signup or login modules:
    * I can click on a Demo User button to log in and allow me access as a normal user.

### Logout

* As a logged-in user, the client can log out via a logout button on the navigation bar.
  * While on any page of the site:
    * User can log out of the account and be redirected to the splash page.

## POSTS

### Create | Post

* As a logged-in user, the user can upload a post.
  * `/post/create` page:
    * User creates a post given the following inputs
      * Photo | Title | Location | Description | Tips
    * Once completed, the user will be redirected to the post `post/:postId`
    * Can also be found at `users/:userId/:postId'

### Read | Get

* Anybody can view the discover page with all posts in a grid to click through.
  * When I'm on the `/discover` page:
    * I can view posted photos.
      * Once client clicks on a photo, it will take them to that specific post with comments posted about that post
      * `/post/:postId`

### Update | Put

* As a logged-in user, posts belonging to the current user can be UPDATED by clicking an "Update Post" button associated with the POST's page `/post/:postId`
  * When clicked, EDIT POST MODULE will show with prefilled information that you can update.

### Delete
* As a logged-in user, posts belonging to the current user can be DELETED by clicking a "Delete Post" button associated with the POST's page `/post/:postId`
  * Once deleted, the user will be redirected to the discover page (`/discover`)

## COMMENTS

### Create | Post

* As a logged-in user, the user can post a comment on any user's post (`/post/:postId`)
  * `/post/:postId` page:
    * User can create a comment by clicking the "Post Comment" button
    * It will post the comment on that `/post/:postId` page

### Read | Get
* As a logged-in user, the user can view comments on a user's post (`/post/:postId`)
  * `/post/:postId` page:
    * Comments will be available for the user's viewing

### Update
* As a logged-in user, the user can update a comment on a post (`/post/:postId`) if comment.user_id === current_user.id
  * `/post/:postId` page:
    * "Update Comment" Button clicked: updated comments will show on the page (`/post/:postId`).

### Delete
* As a logged-in user, the user can delete a comment on a post (`/post/:postId`) if comment.user_id === current_user.id
  * `/post/:postId` page:
    * "Delete Comment" Button clicked: comment will be deleted and be redirected back to the page (`/post/:postId`).