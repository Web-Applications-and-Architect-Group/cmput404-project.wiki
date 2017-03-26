# Posts

This API is a read-only interface to retrieve posts hosted on our server. It supports [pagination]() and [size]() option. 

- [Getting all public posts](#getting-all-public-posts)
- [Retrive a post](#retrive-a-post)
- [Retrieve posts made by a specific author that visible to the currently authenticated user](#retrieve-posts-made-by-a-specific-author-that-visible-to-the-currently-authenticated-user)
- [Retrieve all posts that visible to the currently authenticated user](#retrieve-all-posts-that-visible-to-the-currently-authenticated-user)

In each posts, we have:

* "comments"
* "count"
* "size"
* "next"

All Posts APIs have the same response format. 

An example response of ```GET /service/posts?page=2&size=2``` is shown below:(shows page 2, and each page has 2 posts)

**Method**:

```
GET
```
**Example**:

```
GET /posts

HTTP 200 ok
Allow: GET, HEAD, OPTION
Content-Type: application/json
{ 
   model=Post
   fields = ['visibility','contentType','description','title','content','unlisted']
}
```

---------------------------

## Getting all public posts

- Method: GET
- URL: /service/posts
- Authentication Required: No

**Usage**: 
``` 
GET /service/posts 
```
**Example**:
```c
Test
```

## Retrive a post

- Method: GET
- URL: /service/posts/{post_id}
- Authentication Required: Yes

**Usage**: 
``` 
GET /service/posts/{post_id} 
```

## Retrieve posts made by a specific author that visible to the currently authenticated user

- Method: GET
- URL: /service/author/{author_id}/posts
- Authentication Required: Yes

**Usage**: 
``` 
GET /service/author/{author_id}/posts 
```

## Retrieve all posts that visible to the currently authenticated user

- Method: GET
- URL: /service/author/posts
- Authentication Required: Yes

**Usage**: 
``` 
GET /service/author/posts 
```
