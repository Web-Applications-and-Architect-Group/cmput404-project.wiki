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

**Fail response body** (usually happens when inquiry a non-exist author):
```c
{
	"query": "friends",
        "success":false,
        "message":"Error message"
}
```
status code: 404

## Retrieve all following authors of a specific author

- Method: GET
- URL: /service/author/{author_id}/friends/ 
- Authentication Required: No

**Usage**: 
``` 
GET /service/author/{author_id}/friends/ 
```

**Successful response body**:
```c
{
	"query":"friends",
 	"author":"<authorid>", # where <authorid> is the full URL of the author in question
	"authors": [ //Array of Author UUIDs
	    "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
            "http://host2/author/ae345d54-75b4-431b-adb2-fb6b9e547891"
  	]
}
```
status code: 200 OK

**Fail response body** (usually happens when inquiry a non-exist author):
```c
{
	"query": "friends",
        "success":false,
        "message":"Error message"
}
```
status code: 404

## Inquiry whether two authors are friend

- Method: GET
- URL: /service/author/{author_id1}/friends/{service2}/author/{author_id2}
- Authentication Required: No

**Usage**: 
``` 
GET /service/author/{author_id1}/friends/{service2}/author/{author_id2}
```

**Successful response body**:
```c
{	
        "query":"friends",
        "authors":[ // Array of Author UUIDs
            "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
            "http://127.0.0.1:5454/author/ae345d54-75b4-431b-adb2-fb6b9e547891"
        ],
        "friends": true // boolean true or false
}
```
status code: 200 OK

**Fail response body** (usually happens when inquiry a non-exist author):
```c
{
	"query": "friends",
        "success":false,
        "message":"Error message"
}
```
status code: 404

## Make a friend request

- Method: POST
- URL: /service/friendrequest
- Authentication Required: Yes

**Usage**: 
``` 
POST /service/friendrequest 
```
**Example request body**:
```c
{
	"query":"friendrequest",
	"author": {
		"id":"http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
		"host":"http://127.0.0.1:5454/",
		"displayName":"Greg Johnson",
                "url":"http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013"
	},
	"friend": {
		"id":"e65030b3-81cc-4efb-9d93-79f269e3042c",
		"host":"http://127.0.0.1:8000/",
		"displayName":"shenqidediqiu",
                "url":"http://127.0.0.1:8000/service/author/e65030b3-81cc-4efb-9d93-79f269e3042c"

	}
}
```

**Successful response body**:
```c
HTTP 200 OK
Allow: POST, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "query": "friendrequest",
    "success": true,
    "message": "Friend request sent"
}
```
status code: 200 OK

**Fail response body** (usually happens when sending friend request to a non-exist author):
```c
{
	"query": "friendrequest",
        "success":false,
        "message":"Error message"
}
```
status code: 404
