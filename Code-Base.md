**Comments.py:**
* addComment(APIView): add comment to existing post, knowing post_id
* get_comments(APIView): get comments of an existing post, knowing post_id

**Posts.py:**
* visible_post(APIView): get all posts that are visible to me
* public_post(APIView): get all posts that are public
* upload_post(APIView): upload a new post
* my_post(APIView): view all my posts
* get_one_post(APIView): view the detail of an existing post, knowing post_id

**admin.py:**

**apps.py:**

**models.py:**
* Author
* Post
* Image
* Comment
* Friend
**profile.py:**
* ProfileDetail(APIView)
* EditProfile(APIView)

**serializer.py:**
* PaginationModel
* AuthorSerializer
* FriendSerializer
* PostSerializer
* CommentSerializer
**views.py:**
* signup(request)
* signup_done(request)
* home(request)
* get_posts_render(request)
* get_my_posts_render(request)
* get_visible_post_render(request)


If we are not going to use this part, please delete directly, thanks!
