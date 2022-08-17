# Users

## Sign Up
* If I am not signed up, I want to be able to sign up with a sign-up form.
* When I'm on the /signup page:
  * I may enter my email, username, and preferred password on the form.
  * I will be logged in upon successfully submitting the sign-up form.
    * I will be able to use the app and its features upon being logged in.
  * When I enter invalid data on the sign-up form:
    * The app will prompt me with errors and descriptions of the errors so I may make corrections and sign-up successfully.
## Log in
* If I am signed up but not logged in, I may provide my credentials in the login form and access the app.
  * When I'm on the /login page:
    * I may enter my username and password on the form.
    * I will be granted access to the app and it's features upon successful submission of the log-in form.
* When I enter invalid data on the log-in form:
  * I would like the website to inform me of my errors, and give me a description of why I failed to pass.
## Demo User
* If I do not have a valid account for the app, and want to test the app's features without signing up or logging in with my own personal information.
  * On /signup or /login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal test user.
## Log Out
* As a logged in user, I want to log out of my account.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page allowing me to log back in, or for other users to log-in.
      * In order to easily log out to keep my information safe, and secure.
# Posts
## Create Posts
* As a logged in user, I want to be able to create new posts.
  * While on any page, I may click a button found on the navigation bar:
    * I may upload an image from my device, add a description and submit a new post.
## Viewing Posts
* As a logged in user, I want to be able to view a feed of images from users I'm following, or images of all users..

* When I'm on the /posts page:
  * I may view the most recent posts of other user's I'm following, afterwards a feed of images from my followers/all users will populate based on most recent upload date.
* As a logged in user, I want to be able to view a specific Post and its associated comments and likes.

  * When I'm on the /posts/:id page:
    * I may view the comments, likes, and post content.
      * So that I may read and interact with the thoughts and memes of my friends, and add my own thoughts and memes in the comments.
      * So that I may like the posts and comments made by friends.
## Updating Posts
* As a logged in user, I want to be able to edit my Posts by clicking an Edit button within the post container.
* When I'm on the /posts/:id page:
  * I can click "Edit" to make permanent changes to Post I have made.
## Deleting Posts
* As a logged in user, I want to be able to delete my Post(s) by clicking a Delete button associated with the specific Post.
  * When I'm on the /posts/:id page:
    * I may permanently delete a Post I have made via a delete button.
## Likes
* As a logged in user, I am able to like any post or remove any like from a post.

## Comments
* As a logged in user, I am able to comment on any post as many times as I want
  * If I have commented on a post, I may delete or edit the comment

## Following/Followers
* As a logged in user, I am able to follow other users
  * So that I may view their posts in my feed
  * I want to be able to follow a user when viewing their profile page
    * When I click the "Follow" it should change the display to "Following", in order to know who I am currently following.
* I would like to see total follower/following when viewing a profile page for any user.
