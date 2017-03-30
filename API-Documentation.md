# Overview
This article described the APIs on our project.

- [Posts](#posts)
- [Comments](#comments)
- [Profile](#profile)
- [Friend](#friend)

-----------
# [Posts](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/wiki/Posts-API)
The [Posts API](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/wiki/Posts-API) is a read-only interface to posts hosted on our server.


In each post, we have:
* "author" : The author that made this post.
* "title"   : The title of this post.
* "source"   : where did you get this post from.
* "origin": where is it actually from
* "Content-Type" : The content type of this post.
* "description"    : The short description of this post.
* "published"    : The publish date of this post.
* "categories"    : The categories of this post.
* "visibility"    : The visibility of this post, this post is visible to which group of people.
* "visibleTo"    : This post is visible to some specific author.
* "unlisted"    : True if this post is unlisted, it is shareable by url only.
* "id"           : The uuid of the post.

In each author, we have:
* "display name" : Very much like username, It's just a shown name.
* "id"           : The uuid of the author.
* "github"       : The github link of the author.
* "url"          : The url of this author.
* "host"         : The host of this author.


## Getting all public posts

- Method: GET
- URL: /service/posts
- Authentication Required: No

  [view details](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/wiki/Posts-API#getting-all-public-posts)

## Retrive a post

- Method: GET
- URL: /service/posts/{post_id}
- Authentication Required: Yes

  [view details](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/wiki/Posts-API#retrive-a-post)

## Retrieve posts made by a specific author that visible to the currently authenticated user

- Method: GET
- URL: /service/author/{author_id}/posts
- Authentication Required: Yes

  [view details](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/wiki/Posts-API#retrieve-posts-made-by-a-specific-author-that-visible-to-the-currently-authenticated-user)

## Retrieve all posts that visible to the currently authenticated user

- Method: GET
- URL: /service/author/posts
- Authentication Required: Yes

  [view details](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/wiki/Posts-API#retrieve-all-posts-that-visible-to-the-currently-authenticated-user)

------------------
# [Comments](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/wiki/Comments-API)
The [Comments API](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/wiki/Comments-API) is used to retrieve comments or add new comments in a post.

## Retrieve comments in a post

- Method: GET
- URL: /service/posts/{post_id}/comments
- Authentication Required: No

  [view details](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/wiki/Comments-API#retrieve-comments-in-a-post)

## Adding comments to a post

- Method: POST
- URL: /service/posts/{post_id}/comments
- Authentication Required: Yes

  [view details](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/wiki/Comments-API#adding-comments-to-a-post)

-------------------------
# [Profile](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/wiki/Profile-API)
The [Profile API](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/wiki/Profile-API) is used to retrieve an user's profile.

## Retrieve an user's profile

- Method: GET
- URL: /service/author/{author_id}
- Authentication Required: No

  [view details](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/wiki/Profile-API#retrieve-an-users-profile)

---------
# [Friend](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/wiki/Friend-API)
The [Friend API](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/wiki/Friend-API) will handle the friend inquiry requests from other servers and all the friend requests.

## Retrieve all friends of a specific author that's in the provided author list

- Method: POST
- URL: /service/author/{author_id}/friends/ 
- Authentication Required: No

  [view details](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/wiki/Friend-API#retrieve-all-friends-of-a-specific-author-thats-in-the-provided-author-list)

## Retrieve all following authors of a specific author

- Method: GET
- URL: /service/author/{author_id}/friends/ 
- Authentication Required: No

  [view details](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/wiki/Friend-API#retrieve-all-following-authors-of-a-specific-author)

## Inquiry whether two authors are friend 

- Method: GET
- URL: /service/author/{author_id1}/friends/{service2}/author/{author_id2}
- Authentication Required: No

  [view details](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/wiki/Friend-API#inquiry-whether-two-authors-are-friend)

## Make a friend request

- Method: POST
- URL: /service/friendrequest
- Authentication Required: Yes

  [view details](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/wiki/Friend-API#make-a-friend-request)
