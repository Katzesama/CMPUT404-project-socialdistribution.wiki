## AJAX is Used in the following files:
### posts.html
* function fetchJSON(url): used to fetch the public and my posts in required Json format and then append them to the page. URL to fetch: 'author/myPosts/' , 'posts/'   
  
### otherPosts.html
* function fetchJSON(url): used to fetch the other's posts visible to the current user in required Json format and then append them to the page. URL to fetch: 'author/posts/'   
   
### comments.html
* function fetchJSON(url): used to fetch the comments of the current post in required Json format and then append them to the page. URL to fetch: 'posts/<uuid:post_id>/comments/'
    
### FriendRequest.html
### FriendList.html