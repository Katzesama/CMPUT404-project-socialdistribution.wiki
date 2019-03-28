#  **Our API:** 

## Heroku

We first followed the instructions to Configuring Django Apps for Heroku:

https://devcenter.heroku.com/articles/django-app-configuration


Our application website on Heroku:

https://natto.herokuapp.com/

# **Endpoints:**
## Author
### Signup   
**'signup/'**   
**Allow method:**     
* Get: render the default UserCreationForm.  
* Post: post the default UserCreationForm to server.  
### Login  
**'login/'**   
**Allow method:**     
* Get: render the default login page.  
* Post: login as user and redirect to home page.  
### Logout  
**'logout/'**   
**Allow method:**     
* Get: logout the session and redirect to logged out page.   
### Home Page
**'home/'**   
**Allow method:**     
* Get: render the home page for current user.  
### View my own profile  
### Edit my own profile
### View other's profile
### Add posts
### View all posts that were created by me (contains pagination)
### Add comments to existing post
### View comments of an existing post
### Edit my post content
### Delete my post

## Server Admin
### Use '/admin' to login
* add/modify/remove user
* Allow user to login after signup with my permission
* Able to manage all users' posts
