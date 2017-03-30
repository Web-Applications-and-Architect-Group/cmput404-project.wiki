# Posts

This API is a read-only interface to retrieve posts hosted on our server. It supports [pagination]() and [size]() option. 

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
{
    "query": "posts",
    "count": 2,
    "size": 50,
    "posts": [
        {
            "title": "A",
            "source": "http://127.0.0.1:8000/service/posts/73a61953-e788-4633-ada6-f94cc77901b0",
            "origin": "http://127.0.0.1:8000/service/posts/73a61953-e788-4633-ada6-f94cc77901b0",
            "description": "fds",
            "contentType": "text/plain",
            "content": "fds",
            "author": {
                "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                "host": "http://127.0.0.1:8000",
                "displayName": "admin",
                "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                "github": "",
                "bio": "I love"
            },
            "categories": [],
            "count": 5,
            "size": 50,
            "next": "http://127.0.0.1:8000/service/posts/73a61953-e788-4633-ada6-f94cc77901b0/comments",
            "comments": [
                {
                    "author": {
                        "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "host": "http://127.0.0.1:8000",
                        "displayName": "admin",
                        "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "github": "",
                        "bio": "I love"
                    },
                    "comment": "a",
                    "contentType": "text/plain",
                    "published": "2017-03-26T20:58:51.930942Z",
                    "id": "1326c10e-7009-42c4-b238-95852540b90d"
                },
                {
                    "author": {
                        "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "host": "http://127.0.0.1:8000",
                        "displayName": "admin",
                        "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "github": "",
                        "bio": "I love"
                    },
                    "comment": "AA",
                    "contentType": "text/plain",
                    "published": "2017-03-26T20:59:00.850183Z",
                    "id": "afa4dfe2-3246-4963-88f3-3aae0a125c5d"
                },
                {
                    "author": {
                        "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "host": "http://127.0.0.1:8000",
                        "displayName": "admin",
                        "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "github": "",
                        "bio": "I love"
                    },
                    "comment": "AA",
                    "contentType": "text/plain",
                    "published": "2017-03-26T20:59:04.654843Z",
                    "id": "b4e4e3ca-23dc-4951-bc13-70a2cbe16def"
                },
                {
                    "author": {
                        "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "host": "http://127.0.0.1:8000",
                        "displayName": "admin",
                        "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "github": "",
                        "bio": "I love"
                    },
                    "comment": "A",
                    "contentType": "text/plain",
                    "published": "2017-03-26T21:07:24.170538Z",
                    "id": "8430becd-6f01-4a97-b27c-fbd74477ef91"
                },
                {
                    "author": {
                        "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "host": "http://127.0.0.1:8000",
                        "displayName": "admin",
                        "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "github": "",
                        "bio": "I love"
                    },
                    "comment": "A",
                    "contentType": "text/plain",
                    "published": "2017-03-26T21:07:27.939553Z",
                    "id": "9e01e391-149c-494e-b08f-c13501d3ed0c"
                },
                {
                    "author": {
                        "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "host": "http://127.0.0.1:8000",
                        "displayName": "admin",
                        "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "github": "",
                        "bio": "I love"
                    },
                    "comment": "A",
                    "contentType": "text/plain",
                    "published": "2017-03-26T21:07:33.379709Z",
                    "id": "82599649-253a-40bb-a142-5afd8e2f0f77"
                },
                {
                    "author": {
                        "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "host": "http://127.0.0.1:8000",
                        "displayName": "admin",
                        "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "github": "",
                        "bio": "I love"
                    },
                    "comment": "A",
                    "contentType": "text/plain",
                    "published": "2017-03-26T21:07:37.557195Z",
                    "id": "79c96fc7-d304-4d48-8171-aeb658cdea50"
                }
            ],
            "published": "2017-03-26T21:16:36.316433Z",
            "id": "73a61953-e788-4633-ada6-f94cc77901b0",
            "visibility": "PUBLIC",
            "visibleTo": [],
            "unlisted": false
        },
        {
            "title": "A",
            "source": "http://127.0.0.1:8000/service/posts/c3fececb-ac39-48ef-a882-20879ebda8de",
            "origin": "http://127.0.0.1:8000/service/posts/c3fececb-ac39-48ef-a882-20879ebda8de",
            "description": "A",
            "contentType": "image/png;base64",
            "content": "A",
            "author": {
                "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                "host": "http://127.0.0.1:8000",
                "displayName": "admin",
                "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                "github": "",
                "bio": "I love"
            },
            "categories": [
                "QWER"
            ],
            "count": 1,
            "size": 50,
            "next": "http://127.0.0.1:8000/service/posts/c3fececb-ac39-48ef-a882-20879ebda8de/comments",
            "comments": [
                {
                    "author": {
                        "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "host": "http://127.0.0.1:8000",
                        "displayName": "admin",
                        "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "github": "",
                        "bio": "I love"
                    },
                    "comment": "A",
                    "contentType": "text/plain",
                    "published": "2017-03-26T21:17:17.187214Z",
                    "id": "aecf2611-571d-43bd-922d-301406d423b1"
                }
            ],
            "published": "2017-03-26T21:17:02.394763Z",
            "id": "c3fececb-ac39-48ef-a882-20879ebda8de",
            "visibility": "PUBLIC",
            "visibleTo": [
                5
            ],
            "unlisted": false
        }
    ]
}
```

## Retrive a post

- Method: GET
- URL: /service/posts/{post_id}
- Authentication Required: Yes

**Usage**: 
``` 
GET /service/posts/{post_id} 
```
**Example**:
```c
HTTP 200 OK
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "query": "posts",
    "count": 1,
    "size": 50,
    "posts": [
        {
            "title": "A",
            "source": "http://127.0.0.1:8000/service/posts/c3fececb-ac39-48ef-a882-20879ebda8de",
            "origin": "http://127.0.0.1:8000/service/posts/c3fececb-ac39-48ef-a882-20879ebda8de",
            "description": "A",
            "contentType": "image/png;base64",
            "content": "A",
            "author": {
                "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                "host": "http://127.0.0.1:8000",
                "displayName": "admin",
                "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                "github": "",
                "bio": "I love"
            },
            "categories": [
                "QWER"
            ],
            "count": 1,
            "size": 50,
            "next": "http://127.0.0.1:8000/service/posts/c3fececb-ac39-48ef-a882-20879ebda8de/comments",
            "comments": [
                {
                    "author": {
                        "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "host": "http://127.0.0.1:8000",
                        "displayName": "admin",
                        "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "github": "",
                        "bio": "I love"
                    },
                    "comment": "A",
                    "contentType": "text/plain",
                    "published": "2017-03-26T21:17:17.187214Z",
                    "id": "aecf2611-571d-43bd-922d-301406d423b1"
                }
            ],
            "published": "2017-03-26T21:17:02.394763Z",
            "id": "c3fececb-ac39-48ef-a882-20879ebda8de",
            "visibility": "PUBLIC",
            "visibleTo": [
                5
            ],
            "unlisted": false
        }
    ]
}
```

## Retrieve posts made by a specific author that visible to the currently authenticated user

- Method: GET
- URL: /service/author/{author_id}/posts
- Authentication Required: Yes

**Usage**: 
``` 
GET /service/author/{author_id}/posts 
```
**Example**:
```c
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "query": "posts",
    "count": 2,
    "size": 50,
    "posts": [
        {
            "title": "A",
            "source": "http://127.0.0.1:8000/service/posts/73a61953-e788-4633-ada6-f94cc77901b0",
            "origin": "http://127.0.0.1:8000/service/posts/73a61953-e788-4633-ada6-f94cc77901b0",
            "description": "fds",
            "contentType": "text/plain",
            "content": "fds",
            "author": {
                "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                "host": "http://127.0.0.1:8000",
                "displayName": "admin",
                "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                "github": "",
                "bio": "I love"
            },
            "categories": [],
            "count": 5,
            "size": 50,
            "next": "http://127.0.0.1:8000/service/posts/73a61953-e788-4633-ada6-f94cc77901b0/comments",
            "comments": [
                {
                    "author": {
                        "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "host": "http://127.0.0.1:8000",
                        "displayName": "admin",
                        "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "github": "",
                        "bio": "I love"
                    },
                    "comment": "a",
                    "contentType": "text/plain",
                    "published": "2017-03-26T20:58:51.930942Z",
                    "id": "1326c10e-7009-42c4-b238-95852540b90d"
                },
                {
                    "author": {
                        "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "host": "http://127.0.0.1:8000",
                        "displayName": "admin",
                        "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "github": "",
                        "bio": "I love"
                    },
                    "comment": "AA",
                    "contentType": "text/plain",
                    "published": "2017-03-26T20:59:00.850183Z",
                    "id": "afa4dfe2-3246-4963-88f3-3aae0a125c5d"
                },
                {
                    "author": {
                        "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "host": "http://127.0.0.1:8000",
                        "displayName": "admin",
                        "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "github": "",
                        "bio": "I love"
                    },
                    "comment": "AA",
                    "contentType": "text/plain",
                    "published": "2017-03-26T20:59:04.654843Z",
                    "id": "b4e4e3ca-23dc-4951-bc13-70a2cbe16def"
                },
                {
                    "author": {
                        "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "host": "http://127.0.0.1:8000",
                        "displayName": "admin",
                        "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "github": "",
                        "bio": "I love"
                    },
                    "comment": "A",
                    "contentType": "text/plain",
                    "published": "2017-03-26T21:07:24.170538Z",
                    "id": "8430becd-6f01-4a97-b27c-fbd74477ef91"
                },
                {
                    "author": {
                        "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "host": "http://127.0.0.1:8000",
                        "displayName": "admin",
                        "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "github": "",
                        "bio": "I love"
                    },
                    "comment": "A",
                    "contentType": "text/plain",
                    "published": "2017-03-26T21:07:27.939553Z",
                    "id": "9e01e391-149c-494e-b08f-c13501d3ed0c"
                },
                {
                    "author": {
                        "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "host": "http://127.0.0.1:8000",
                        "displayName": "admin",
                        "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "github": "",
                        "bio": "I love"
                    },
                    "comment": "A",
                    "contentType": "text/plain",
                    "published": "2017-03-26T21:07:33.379709Z",
                    "id": "82599649-253a-40bb-a142-5afd8e2f0f77"
                },
                {
                    "author": {
                        "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "host": "http://127.0.0.1:8000",
                        "displayName": "admin",
                        "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "github": "",
                        "bio": "I love"
                    },
                    "comment": "A",
                    "contentType": "text/plain",
                    "published": "2017-03-26T21:07:37.557195Z",
                    "id": "79c96fc7-d304-4d48-8171-aeb658cdea50"
                }
            ],
            "published": "2017-03-26T21:16:36.316433Z",
            "id": "73a61953-e788-4633-ada6-f94cc77901b0",
            "visibility": "PUBLIC",
            "visibleTo": [],
            "unlisted": false
        },
        {
            "title": "A",
            "source": "http://127.0.0.1:8000/service/posts/c3fececb-ac39-48ef-a882-20879ebda8de",
            "origin": "http://127.0.0.1:8000/service/posts/c3fececb-ac39-48ef-a882-20879ebda8de",
            "description": "A",
            "contentType": "image/png;base64",
            "content": "A",
            "author": {
                "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                "host": "http://127.0.0.1:8000",
                "displayName": "admin",
                "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                "github": "",
                "bio": "I love"
            },
            "categories": [
                "QWER"
            ],
            "count": 1,
            "size": 50,
            "next": "http://127.0.0.1:8000/service/posts/c3fececb-ac39-48ef-a882-20879ebda8de/comments",
            "comments": [
                {
                    "author": {
                        "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "host": "http://127.0.0.1:8000",
                        "displayName": "admin",
                        "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "github": "",
                        "bio": "I love"
                    },
                    "comment": "A",
                    "contentType": "text/plain",
                    "published": "2017-03-26T21:17:17.187214Z",
                    "id": "aecf2611-571d-43bd-922d-301406d423b1"
                }
            ],
            "published": "2017-03-26T21:17:02.394763Z",
            "id": "c3fececb-ac39-48ef-a882-20879ebda8de",
            "visibility": "PUBLIC",
            "visibleTo": [
                5
            ],
            "unlisted": false
        }
    ]
}
```

## Retrieve all posts that visible to the currently authenticated user

- Method: GET
- URL: /service/author/posts
- Authentication Required: Yes

**Usage**: 
``` 
GET /service/author/posts 
```
**Example**:
```c
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "query": "posts",
    "count": 4,
    "size": 50,
    "posts": [
        {
            "title": "A",
            "source": "http://127.0.0.1:8000/service/posts/73a61953-e788-4633-ada6-f94cc77901b0",
            "origin": "http://127.0.0.1:8000/service/posts/73a61953-e788-4633-ada6-f94cc77901b0",
            "description": "fds",
            "contentType": "text/plain",
            "content": "fds",
            "author": {
                "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                "host": "http://127.0.0.1:8000",
                "displayName": "admin",
                "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                "github": "",
                "bio": "I love"
            },
            "categories": [],
            "count": 5,
            "size": 50,
            "next": "http://127.0.0.1:8000/service/posts/73a61953-e788-4633-ada6-f94cc77901b0/comments",
            "comments": [
                {
                    "author": {
                        "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "host": "http://127.0.0.1:8000",
                        "displayName": "admin",
                        "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "github": "",
                        "bio": "I love"
                    },
                    "comment": "a",
                    "contentType": "text/plain",
                    "published": "2017-03-26T20:58:51.930942Z",
                    "id": "1326c10e-7009-42c4-b238-95852540b90d"
                },
                {
                    "author": {
                        "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "host": "http://127.0.0.1:8000",
                        "displayName": "admin",
                        "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "github": "",
                        "bio": "I love"
                    },
                    "comment": "AA",
                    "contentType": "text/plain",
                    "published": "2017-03-26T20:59:00.850183Z",
                    "id": "afa4dfe2-3246-4963-88f3-3aae0a125c5d"
                },
                {
                    "author": {
                        "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "host": "http://127.0.0.1:8000",
                        "displayName": "admin",
                        "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "github": "",
                        "bio": "I love"
                    },
                    "comment": "AA",
                    "contentType": "text/plain",
                    "published": "2017-03-26T20:59:04.654843Z",
                    "id": "b4e4e3ca-23dc-4951-bc13-70a2cbe16def"
                },
                {
                    "author": {
                        "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "host": "http://127.0.0.1:8000",
                        "displayName": "admin",
                        "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "github": "",
                        "bio": "I love"
                    },
                    "comment": "A",
                    "contentType": "text/plain",
                    "published": "2017-03-26T21:07:24.170538Z",
                    "id": "8430becd-6f01-4a97-b27c-fbd74477ef91"
                },
                {
                    "author": {
                        "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "host": "http://127.0.0.1:8000",
                        "displayName": "admin",
                        "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "github": "",
                        "bio": "I love"
                    },
                    "comment": "A",
                    "contentType": "text/plain",
                    "published": "2017-03-26T21:07:27.939553Z",
                    "id": "9e01e391-149c-494e-b08f-c13501d3ed0c"
                },
                {
                    "author": {
                        "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "host": "http://127.0.0.1:8000",
                        "displayName": "admin",
                        "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "github": "",
                        "bio": "I love"
                    },
                    "comment": "A",
                    "contentType": "text/plain",
                    "published": "2017-03-26T21:07:33.379709Z",
                    "id": "82599649-253a-40bb-a142-5afd8e2f0f77"
                },
                {
                    "author": {
                        "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "host": "http://127.0.0.1:8000",
                        "displayName": "admin",
                        "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "github": "",
                        "bio": "I love"
                    },
                    "comment": "A",
                    "contentType": "text/plain",
                    "published": "2017-03-26T21:07:37.557195Z",
                    "id": "79c96fc7-d304-4d48-8171-aeb658cdea50"
                }
            ],
            "published": "2017-03-26T21:16:36.316433Z",
            "id": "73a61953-e788-4633-ada6-f94cc77901b0",
            "visibility": "PUBLIC",
            "visibleTo": [],
            "unlisted": false
        },
        {
            "title": "visible to a1",
            "source": "http://127.0.0.1:8000/service/posts/817c3405-0585-4c1a-92b5-a88af2e3d119",
            "origin": "http://127.0.0.1:8000/service/posts/817c3405-0585-4c1a-92b5-a88af2e3d119",
            "description": "visible to a1",
            "contentType": "text/plain",
            "content": "visible to a1",
            "author": {
                "id": "0862bea9-9f53-4648-abaa-1155994ba747",
                "host": "http://127.0.0.1:8000",
                "displayName": "a2",
                "url": "http://127.0.0.1:8000/service/author/0862bea9-9f53-4648-abaa-1155994ba747",
                "github": "",
                "bio": ""
            },
            "categories": [
                ""
            ],
            "count": 0,
            "size": 50,
            "next": "http://127.0.0.1:8000/service/posts/817c3405-0585-4c1a-92b5-a88af2e3d119/comments",
            "comments": [],
            "published": "2017-03-26T20:22:53.229884Z",
            "id": "817c3405-0585-4c1a-92b5-a88af2e3d119",
            "visibility": "PRIVATE",
            "visibleTo": [
                2
            ],
            "unlisted": false
        },
        {
            "title": "visible to a2",
            "source": "http://127.0.0.1:8000/service/posts/9a96d5d1-35ec-4638-99f2-4ca6017e24a8",
            "origin": "http://127.0.0.1:8000/service/posts/9a96d5d1-35ec-4638-99f2-4ca6017e24a8",
            "description": "visible to a2",
            "contentType": "text/plain",
            "content": "visible to a2",
            "author": {
                "id": "af2a0a13-260d-49b6-a249-0fbef9062f60",
                "host": "http://127.0.0.1:8000",
                "displayName": "a1",
                "url": "http://127.0.0.1:8000/service/author/af2a0a13-260d-49b6-a249-0fbef9062f60",
                "github": "",
                "bio": ""
            },
            "categories": [],
            "count": 0,
            "size": 50,
            "next": "http://127.0.0.1:8000/service/posts/9a96d5d1-35ec-4638-99f2-4ca6017e24a8/comments",
            "comments": [],
            "published": "2017-03-26T20:24:07.141953Z",
            "id": "9a96d5d1-35ec-4638-99f2-4ca6017e24a8",
            "visibility": "PRIVATE",
            "visibleTo": [
                4
            ],
            "unlisted": false
        },
        {
            "title": "A",
            "source": "http://127.0.0.1:8000/service/posts/c3fececb-ac39-48ef-a882-20879ebda8de",
            "origin": "http://127.0.0.1:8000/service/posts/c3fececb-ac39-48ef-a882-20879ebda8de",
            "description": "A",
            "contentType": "image/png;base64",
            "content": "A",
            "author": {
                "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                "host": "http://127.0.0.1:8000",
                "displayName": "admin",
                "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                "github": "",
                "bio": "I love"
            },
            "categories": [
                "QWER"
            ],
            "count": 1,
            "size": 50,
            "next": "http://127.0.0.1:8000/service/posts/c3fececb-ac39-48ef-a882-20879ebda8de/comments",
            "comments": [
                {
                    "author": {
                        "id": "46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "host": "http://127.0.0.1:8000",
                        "displayName": "admin",
                        "url": "http://127.0.0.1:8000/service/author/46cf87c8-58be-4b46-a957-16cab5e039ca",
                        "github": "",
                        "bio": "I love"
                    },
                    "comment": "A",
                    "contentType": "text/plain",
                    "published": "2017-03-26T21:17:17.187214Z",
                    "id": "aecf2611-571d-43bd-922d-301406d423b1"
                }
            ],
            "published": "2017-03-26T21:17:02.394763Z",
            "id": "c3fececb-ac39-48ef-a882-20879ebda8de",
            "visibility": "PUBLIC",
            "visibleTo": [
                5
            ],
            "unlisted": false
        }
    ]
}
```
