# Posts

This API is a read-only interface to all the posts that host on our server. It supports pagination and size option. All Posts APIs have the same response format. 

An example response of ```GET /service/posts?page=2&size=2``` is shown below:
```c
{ 
   "example": "needs to add an example here"
}
```

## Getting all public posts

- Method: GET
- URL: /service/posts
- Authentication Required: No

**Usage**: 
``` 
GET /service/posts 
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
