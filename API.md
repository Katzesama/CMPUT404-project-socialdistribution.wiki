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
         
**'friendrequest/'**   
**Allow method:** 
'''
'''
* Post: For local author, allows author to make a friend request. For remote user, check if user is authenticated, if so get the body of request and decide to create or update local friend request. 

Remote user example data required:
{
"username": "123",
"password": "password"
}
```
example send data:
{
	"query":"friendrequest",
	"author": {
		"id":"http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
		"host":"http://127.0.0.1:5454/",
		"displayName":"Greg Johnson"
                "url":"http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
	},
	"friend": {
		"id":"http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e637281",
		"host":"http://127.0.0.1:5454/",
		"displayName":"Lara Croft",
                "url":"http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",

	}
}
```

* Put: Not used anymore
---
### Update Friend Request       
**'updatefriend/'**   
**Allow method:** 
* Post: 
```
example send data:
{
    'decision': decision,
    'friend_url': JSON.stringify(friend_url)
}
```

* Put: Not used anymore
---
### Remote user get data of a local server author
**'author/<authorid>/'(API)**   
For local user please login first.   
For Remote user, please send the username and password of your server node in the request body.    
**Allow method:**   
*Get:   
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
```
```
example send data:
{
  "id":"http://service/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
  "host":"http://127.0.0.1:5454/",
  "displayName":"Lara",
  "url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
  "friends": [
    {
      "id":"http://127.0.0.1:5454/author/8d919f29c12e8f97bcbbd34cc908f19ab9496989",
      "host":"http://127.0.0.1:5454/",
      "displayName":"Greg",
      "url": "http://127.0.0.1:5454/author/8d919f29c12e8f97bcbbd34cc908f19ab9496989"
    }
  ],
```
---
### Ask a service if anyone in the list is a friend
**'author/<authorid>/friends'(API)**     
For Remote user, please send the username and password of your server node in the request body.    
**Allow method:**   
*Get:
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
```
``` 
example send data:
{
	"query":"friends",
	# Array of Author UUIDs
	"authors":[
		"http://host3/author/de305d54-75b4-431b-adb2-eb6b9e546013",
		"http://host2/author/ae345d54-75b4-431b-adb2-fb6b9e547891",
	]
}
``` 
*Post: ask a service if anyone in the list is a friend
``` 
Remote user example data required:
{
"username": "123",
"password": "password"
}
``` 
``` 
example send data:
{
	"query":"friends",
	"author":"<authorid>",
	# Array of Author ids
	"authors": [
	    "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
		"http://127.0.0.1:5454/author/ae345d54-75b4-431b-adb2-fb6b9e547891",
		"...",
		"...",
		"..."
  	]
}
``` 
---
### Ask a service if 2 authors are friends
**'author/<authorid1>/friends/<service2>/author/<authorid2>/'(API)**
Local user must login first     
For Remote user, please send the username and password of your server node in the request body.    
**Allow method:**   
*Get:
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
```
```
example response data
{	"query":"friends",
        # Array of Author UUIDs
        "authors":[
            "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
            "http://127.0.0.1:5454/author/ae345d54-75b4-431b-adb2-fb6b9e547891"
        ],
        # boolean true or false
        "friends": true
}
```





---
## Server Admin
### Use '/admin' to login
* add/modify/remove user
* Allow user to login after signup with my permission
* Able to manage all users' posts
