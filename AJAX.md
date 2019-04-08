## AJAX is Used in the following files:
### posts.html
* function fetchJSON(url): used to fetch the public and my posts in required Json format and then append them to the page. URL to fetch: 'author/myPosts/' , 'posts/'   
  
### otherPosts.html
* function fetchJSON(url): used to fetch the other's posts visible to the current user in required Json format and then append them to the page. URL to fetch: 'author/posts/'   
   
### comments.html
* function fetchJSON(url): used to fetch the comments of the current post in required Json format and then append them to the page. URL to fetch: 'posts/<uuid:post_id>/comments/'
    
### FriendRequest.html  
* function fetchJSON(url): used to fetch the all the friend requests that are sent to the current user in required Json format and then append them to the page. URL to fetch: 'friendrequest/'  

* function HandleFriendRequest(url, decision, friend_url): used to send the decision that the current user makes to the friend request(accept or decline) in required Json format to the backend. URL to fetch: 'updatefriend/'  
    
### FriendList.html
* function fetchJSON(url): used to fetch the all the friends of the current user in required Json format and then append them to the page. URL to fetch: 'myfriends/'   
    
* function HandleFriendRequest(url): used to send the delete friend decision that the current user makes to the friend object in required Json format to the backend. URL to fetch: 'myfriends/views/<friendid>/delete/' 