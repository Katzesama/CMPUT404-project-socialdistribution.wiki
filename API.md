#  **Our API:** 

## Heroku

We first followed the instructions to Configuring Django Apps for Heroku:

https://devcenter.heroku.com/articles/django-app-configuration


Our application website on Heroku:

https://natto.herokuapp.com/

# **API Endpoints:**
## Author
### View my own profile 
--- 
### Edit my own profile
---
### View other's profile
---
### Add posts
**'addpost/'**   
**Allow method:**    
* Get:
```
example return:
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
```
* Post: 
```
example send data:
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
```
---
### View all posts that were created by me (contains pagination)  
**'author/myPosts/'**   
**Allow method:**       
* Get:   
For local user please login first.   
For Remote user, please send the username and password of your server node in the request body.   
```  
Remote user example data required:
{
"username": "123",
"password": "password"
}
```  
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
**'author/posts/'(API)**   
**Allow method:**       
* Get:
For local user please login first.   
For Remote user, please send the username and password of your server node and also your author id in the request body.
```  
Remote user example data required:
{
"username": "123",
"password": "password",
"id": "e7a1ea93-8905-4dde-874b-79a3cf2d57d9"
}
```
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
**'posts/<uuid:post_id>/comments/view/add_comment/'**   
**Allow method:**
* Post:
if you are remote user please send the username and password of your server node in the request body.
```  
Remote user example data required:
{
"username": "123",
"password": "password",
}
```
```
expected send data:
"comment":
        {
            "id": "78ad9c4a-1285-4611-9f75-4725acdd2e4b",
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
            "contentType": "text/plain",
            "comment": "hihi",
            "published": "2019-03-29T17:39:55.624565Z",
            "post_id": "1e1eb041-9208-47c2-9c51-504f78e5f219"
        }
```
---
### View comments of an existing post
**'posts/<uuid:post_id>/comments/'**   
**Allow method:** 
* Get:
```
example return:
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "query": "comments",
    "count": 1,
    "size": 50,
    "comments": [
        {
            "id": "78ad9c4a-1285-4611-9f75-4725acdd2e4b",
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
            "contentType": "text/plain",
            "comment": "hihi",
            "published": "2019-03-29T17:39:55.624565Z",
            "post_id": "1e1eb041-9208-47c2-9c51-504f78e5f219"
        }
    ]
}
```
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
