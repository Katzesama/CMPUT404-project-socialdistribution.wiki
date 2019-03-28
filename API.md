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
---
### Login  
**'login/'**   
**Allow method:**     
* Get: render the default login page.  
* Post: login as user and redirect to home page. 
--- 
### Logout  
**'logout/'**   
**Allow method:**     
* Get: logout the session and redirect to logged out page.   
---
### Home Page
**'home/'**   
**Allow method:**     
* Get: render the home page for current user.  
---
### View my own profile 
--- 
### Edit my own profile
---
### View other's profile
---
### Add posts
---
### View all posts that were created by me (contains pagination)  
**'author/myPosts/views/'**   
**Allow method:**     
* Get: render a page of posts created by the current user. 
         
**'author/myPosts/'(API)**   
**Allow method:**       
* Get: 
```
example return:   
HTTP 200 OK   
Allow: GET, HEAD, OPTIONS    
Content-Type: application/json     
Vary: Accept    
     
{     
    "query": "posts",  
    "count": 1,
    "size": 50,
    "posts": [
        {
            "title": "markdown",
            "source": "http://natto.herokuapp.com/posts/915cac89-b963-43a1-a4e1-b6b268c8a567",
            "origin": "http://natto.herokuapp.com/posts/915cac89-b963-43a1-a4e1-b6b268c8a567",
            "description": "ddf",
            "contentType": "text/markdown",
            "content": "# Title",
            "author": {
                "id": "e7a1ea93-8905-4dde-874b-79a3cf2d57d9",
                "host": "http://natto.herokuapp.com",
                "displayName": "123",
                "url": "http://natto.herokuapp.com/author/e7a1ea93-8905-4dde-874b-79a3cf2d57d9",
                "github": null,
                "firstName": "",
                "lastName": "",
                "email": "",
                "bio": "",
                "image": "default.img",
                "user": 3
            },
            "categories": "",
            "count": 0,
            "size": 50,
            "next": "http://natto.herokuapp.com/posts/915cac89-b963-43a1-a4e1-b6b268c8a567/comments",
            "comments": [],
            "published": "2019-03-27T22:48:46.628582Z",
            "id": "915cac89-b963-43a1-a4e1-b6b268c8a567",
            "visibility": "PUBLIC",
            "visibleTo": "",
            "unlisted": false
        }
    ]
}
```
---
### View other's posts that are visible to me   
**'author/posts/views/'**   
**Allow method:**     
* Get: render a page of posts that are visible to the current user. 
         
**'author/posts/'(API)**   
**Allow method:**       
* Get:
```
expected return:
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "query": "posts",
    "count": 1,
    "size": 50,
    "posts": [
        {
            "title": "markdown",
            "source": "http://natto.herokuapp.com/posts/915cac89-b963-43a1-a4e1-b6b268c8a567",
            "origin": "http://natto.herokuapp.com/posts/915cac89-b963-43a1-a4e1-b6b268c8a567",
            "description": "ddf",
            "contentType": "text/markdown",
            "content": "# Title",
            "author": {
                "id": "e7a1ea93-8905-4dde-874b-79a3cf2d57d9",
                "host": "http://natto.herokuapp.com",
                "displayName": "123",
                "url": "http://natto.herokuapp.com/author/e7a1ea93-8905-4dde-874b-79a3cf2d57d9",
                "github": null,
                "firstName": "",
                "lastName": "",
                "email": "",
                "bio": "",
                "image": "default.img",
                "user": 3
            },
            "categories": "",
            "count": 0,
            "size": 50,
            "next": "http://natto.herokuapp.com/posts/915cac89-b963-43a1-a4e1-b6b268c8a567/comments",
            "comments": [],
            "published": "2019-03-27T22:48:46.628582Z",
            "id": "915cac89-b963-43a1-a4e1-b6b268c8a567",
            "visibility": "PUBLIC",
            "visibleTo": "",
            "unlisted": false
        }
    ]
}
```   
---
### Add comments to existing post
---
### View comments of an existing post
---
### Edit my post content
---
### Delete my post
---
### Handle Friend Request
**'friendrequest/view/'**   
**Allow method:**     
* Get: render a page of friend requests that are sent to the current user. 
         
**'friendrequest/'(API)**   
**Allow method:** 
* Get:
'''
'''
* Post:
* Put:
---

## Server Admin
### Use '/admin' to login
* add/modify/remove user
* Allow user to login after signup with my permission
* Able to manage all users' posts
