# Friend

The Friend API will handle the friend inquiry requests from other servers and all the friend requests.

- [Retrieve all friends of a specific author that's in the provided author list](#retrieve-all-friends-of-a-specific-author-thats-in-the-provided-author-list)
- [Retrieve all following authors of a specific author](#retrieve-all-following-authors-of-a-specific-author)
- [Inquiry whether two authors are friend](#inquiry-whether-two-authors-are-friend) [#TODO]()
- [Make a friend request](#make-a-friend-request)

---------------------------

## Retrieve all friends of a specific author that's in the provided author list

- Method: POST
- URL: /service/author/{author_id}/friends/ 
- Authentication Required: No

**Usage**: 
``` 
POST /service/author/{author_id}/friends/ 
```
**Example request body**:
```c
{
	"query":"friends",
	"author":"<authorid>",
	# Array of Author ids
	"authors": [
	    "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
		"http://127.0.0.1:5454/author/ae345d54-75b4-431b-adb2-fb6b9e547891"
  	]
}
```

**Successful response body**:
```c
{
	"query":"friends",
 	"author":"<authorid>", # where <authorid> is the full URL of the author in question
 	# Array of Author ids who are friends
	"authors": [
	    "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
  	]
}
```
status code: 200 OK

**Fail response body** (usually happens when trying to add comments in a non-visible post):
```c
{
	"query": "friends",
        "success":false,
        "message":"Error message"
}
```
status code: 4xx 

## Retrieve all following authors of a specific author

- Method: GET
- URL: /service/author/{author_id}/friends/ 
- Authentication Required: No

## Inquiry whether two authors are friend

- Method: GET
- URL: /service/author/{author_id1}/friends/{service2}/author/{author_id2}
- Authentication Required: No

## Make a friend request

- Method: POST
- URL: /service/friendrequest
- Authentication Required: Yes