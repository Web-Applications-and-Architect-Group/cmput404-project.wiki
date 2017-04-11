# Comments

This API is used to pull comments from a post or add comments to a post. This API supports [pagination]() and [size]() option.

- [Retrieve comments in a post](#retrieve-comments-in-a-post)
- [Adding comments to a post](#adding-comments-to-a-post)

---------------------------

In each comments, we have:
* "author" : The author that made this comment.
* "post"   : Which post is this comment belongs to.
* "size"   : The size of the comment.
* "post_id": The uuid of this post.
* "Content-Type" : The content type of this comment.
* "published"    : The publish date of this comment.
* "id"    : The uuid of the comment.

In each author, we have:
* "display name" : Very much like username, It's just a shown name.
* "id"           : The uuid of the author.
* "github"       : The github link of the author.
* "url"          : The url of this author.
* "host"         : The host of this author.

## Retrieve comments in a post

- Method: GET
- URL: /service/posts/{post_id}/comments
- Authentication Required: No

**Usage**: 
``` 
GET /service/posts/{post_id}/comments
```
**Example**:
```
GET /service/posts/99ed7a08-067c-4ab8-8284-e94d914381f4/comments
```
```c
HTTP 200 OK
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "query": "comments",
    "count": 3,
    "size": 5,
    "comments": [
        {
            "author": {
                "id": "983dfeca-4b2c-42e0-bbc0-f32d1abc81f3",
                "host": "http://127.0.0.1:8000",
                "displayName": "admin",
                "url": "http://127.0.0.1:8000/service/author/983dfeca-4b2c-42e0-bbc0-f32d1abc81f3",
                "github": "",
                "bio": ""
            },
            "comment": "A",
            "contentType": "text/plain",
            "published": "2017-03-26T23:09:52.059167Z",
            "id": "838f103b-7f36-421e-bef4-43e48a681773"
        },
        {
            "author": {
                "id": "983dfeca-4b2c-42e0-bbc0-f32d1abc81f3",
                "host": "http://127.0.0.1:8000",
                "displayName": "admin",
                "url": "http://127.0.0.1:8000/service/author/983dfeca-4b2c-42e0-bbc0-f32d1abc81f3",
                "github": "",
                "bio": ""
            },
            "comment": "B",
            "contentType": "text/plain",
            "published": "2017-03-26T23:09:54.806971Z",
            "id": "52fc2313-cd5e-4797-a55e-3d4c12ea1870"
        },
        {
            "author": {
                "id": "983dfeca-4b2c-42e0-bbc0-f32d1abc81f3",
                "host": "http://127.0.0.1:8000",
                "displayName": "admin",
                "url": "http://127.0.0.1:8000/service/author/983dfeca-4b2c-42e0-bbc0-f32d1abc81f3",
                "github": "",
                "bio": ""
            },
            "comment": "AAAAAAAA",
            "contentType": "text/plain",
            "published": "2017-03-26T23:09:58.588914Z",
            "id": "2d0ef6de-a1f8-4bf3-9721-d74daae693f6"
        }
    ]
}
```
An example response of ```GET http://service/posts/{post_id}/comments?page=2&size=2``` is shown below:
```c
HTTP 200 OK
Allow: GET, POST
Content-Type: application/json

{
	"query": "comments",
    	"count": 1,
    	"size": 50,
        "next": "http://service/posts/{post_id}/comments?page=5",
    	"previous": "http://service/posts/{post_id}/comments?page=3",
        "comments":[{
        	"author":{
                	"id":"http://127.0.0.1:5454/8d919f29c12e8f97bcbbd34cc908f19ab9496989",
                	"host":"http://127.0.0.1:5454/",
                	"displayName":"Admin2"
        	},
        	"comment":"Sick Olde English"
       		"published":"2015-03-09T13:07:04+00:00",
                "id":"5471fe89-7697-4625-a06e-b3ad18577b72"
        }]
}
```

## Adding comments to a post

- Method: POST
- URL: /service/posts/{post_id}/comments
- Authentication Required: Yes

**Usage**: 
``` 
POST /service/posts/{post_id}/comments 
```
**Example request body**:
```c
HTTP 200 OK
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "query": "comments",
    "count": 1,
    "size": 5,
    "comments": [
        {
            "author": {
                "id": "http://127.0.0.1:8000/service/posts/679ee868-74d9-49d0-822a-985d9f08a861",
                "host": "http://127.0.0.1:5454/",
                "displayName": "Greg Johnson",
                "url": "http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
                "github": "http://github.com/gjohnson",
                "bio": ""
            },
            "comment": "Sick Olde English",
            "contentType": "text/plain",
            "published": "2017-03-26T23:16:15.353430Z",
            "id": "de305d54-75b4-431b-adb2-eb6b9e546013"
        }
    ]
}
```

**Successful response body**:
```c
{
	"query": "addComment",
        "success":true,
        "message":"Comment Added"
}
```
status code: 200 OK

**Fail response body** (usually happens when trying to add comments in a non-visible post):
```c
{
	"query": "addComment",
        "success":false,
        "message":"Comment not allowed"
}
```
status code: 403 Forbidden