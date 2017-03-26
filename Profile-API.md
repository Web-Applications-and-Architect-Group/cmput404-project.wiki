# Profile
The [Profile API](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/wiki/Comments-API) is used to retrieve an user's profile.

In each profile, we have:
* "id" : The uuid of the author.
* "host"   : Which server does this author belongs to.
* "displayName"   : Just like username, This is the name that will be shown to other authors.
* "url": The url of this author.
* "github" : The github of this author.
* "bio"    : The bio(short description) of this auhtor.

## Retrieve an user's profile

- Method: GET
- URL: /service/author/{author_id}
- Authentication Required: No

**Usage**:
```
GET /service/author/{author_id}
```

**Example response body**:
```c
{
  "id":"http://service/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
  "host":"http://127.0.0.1:5454/",
  "displayName":"Lara",
  "url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
  "friends": [
    {
      "id":"8d919f29c12e8f97bcbbd34cc908f19ab9496989",
      "host":"http://127.0.0.1:5454/",
      "displayName":"Greg",
      "url": "http://127.0.0.1:5454/author/8d919f29c12e8f97bcbbd34cc908f19ab9496989"
    }
  ],

  "github": "http://github.com/lara",
  "firstName": "Lara",
  "lastName": "Smith",
  "email": "lara@lara.com",
  "bio": "Hi, I'm Lara"
}
```
**Example**:
```
GET /service/author/e65030b3-81cc-4efb-9d93-79f269e3042c
```
```c
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": "e65030b3-81cc-4efb-9d93-79f269e3042c",
    "host": "http://127.0.0.1:8000",
    "displayName": "shenqidediqiu",
    "url": "http://127.0.0.1:8000/service/author/e65030b3-81cc-4efb-9d93-79f269e3042c",
    "github": "",
    "bio": ""
}
```