# Comments

This API is used to pull comments from a post or add comments to a post. This API supports [pagination]() and [size]() option.

- [Retrieve comments in a post](#retrieve-comments-in-a-post)
- [Adding comments to a post](#adding-comments-to-a-post)

---------------------------

In each comments, we have:
* "author"
* "post"
* "size"
* "post_id"
*

In each author, we have:
* "display name"
* "id"
* "github"
* "url"
* "host"

## Retrieve comments in a post

- Method: GET
- URL: /service/posts/{post_id}/comments
- Authentication Required: No

**Usage**: 
``` 
GET /service/posts/{post_id}/comments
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
{
	"query": "addComment",
	"post":"http://whereitcamefrom.com/posts/zzzzz",
	"comment":{
	    "author":{
	           # ID of the Author
                   "id":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
		   "host":"http://127.0.0.1:5454/",
		   "displayName":"Greg Johnson",
                   "url":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
		   "github": "http://github.com/gjohnson"
	   },
	   "comment":"Sick Olde English",
	   "contentType":"text/markdown",
	   "published":"2015-03-09T13:07:04+00:00",
	   "id":"de305d54-75b4-431b-adb2-eb6b9e546013"
	}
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