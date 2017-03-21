This article described all the current exist API on our project.

-----------
# Posts
The [Posts API](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/wiki/Posts-API) is a read-only interface to posts hosted on our server.

## [Getting all public posts](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/wiki/Posts-API#getting-all-public-posts)

- Method: GET
- URL: /service/posts
- Authentication Required: No

## [Retrive a post](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/wiki/Posts-API#)

- Method: GET
- URL: /service/posts/{post_id}
- Authentication Required: Yes

## [Retrieve posts made by a specific author that visible to the currently authenticated user](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/wiki/Posts-API#)

- Method: GET
- URL: /service/author/{author_id}/posts
- Authentication Required: Yes

## [Retrieve all posts that visible to the currently authenticated user](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/wiki/Posts-API#)

- Method: GET
- URL: /service/author/posts
- Authentication Required: Yes

------------------
# Comments
The [Comments API](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/wiki/Comments-API) is used to retrieve comments or add new comments in a post.

## [Retrieve comments in a post]()

- Method: GET
- URL: /service/posts/{post_id}/comments
- Authentication Required: No

## [Adding comments to a post]()

- Method: POST
- URL: /service/posts/{post_id}/comments
- Authentication Required: Yes

-------------------------
# Profile
The [Profile API](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/wiki/Comments-API) is used to retrieve an user's profile.

## [Retrieve an user's profile]()

- Method: GET
- URL: /service/author/{author_id}
- Authentication Required: No

---------
# Friend
The [Friend API]() will handle the friend inquiry from other servers and all the friend requests.

## [Retrieve all friends of a specific author that's in the provided author list]()

- Method: POST
- URL: /service/author/{author_id}/friends/ 
- Authentication Required: No

## [Retrieve all following authors of a specific author]()

- Method: GET
- URL: /service/author/{author_id}/friends/ 
- Authentication Required: No

## [Inquiry whether two authors are friend]() #TODO

- Method: GET
- URL: /service/author/{author_id1}/friends/{service2}/author/{author_id2}
- Authentication Required: No

## [Make a friend request]()

- Method: POST
- URL: /service/friendrequest
- Authentication Required: Yes
