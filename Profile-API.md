# Profile
The [Profile API](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/wiki/Comments-API) is used to retrieve an user's profile.

## [Retrieve an user's profile]()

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

  # Optional attributes
  "github": "http://github.com/lara",
  "firstName": "Lara",
  "lastName": "Smith",
  "email": "lara@lara.com",
  "bio": "Hi, I'm Lara"
}
```