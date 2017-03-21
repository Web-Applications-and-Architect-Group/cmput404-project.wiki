# Comments

List of comments in a post or add comments to a post. This API supports [pagination]() and [size]() option.

- [Getting all public posts](#getting-all-public-posts)
- [Retrive a post](#retrive-a-post)

All Posts APIs have the same response format. 

An example response of ```GET /service/posts?page=2&size=2``` is shown below:
```c
{ 
   "example": "needs to add an example here"
}
```

---------------------------

## Retrieve comments in a post

- Method: GET
- URL: /service/posts/{post_id}/comments
- Authentication Required: No

**Usage**: 
``` 
GET /service/posts/{post_id}/comments
```

## Adding comments to a post

- Method: POST
- URL: /service/posts/{post_id}/comments
- Authentication Required: Yes

**Usage**: 
``` 
POST /service/posts/{post_id}/comments 
```