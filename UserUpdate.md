### HTTP

```http
POST /api/UserUpdate/ HTTP/1.1
Content-Type: application/json
Authorization: Token 6865295e8ff239a7518bdde33c03858a7bfaa982
Host: localhost:8003
Content-Length: 199

{
 "username": "nirmo22",
 "usernameNew": "nirmo22",
 "password": "p@ssw0rd241",
 "isSuperuser": false,
 "firstName": "Nirmala",
 "lastName": "Sari",
 "isActive": true,
 "email": "admin@numria.com"
}
```

### Response

```json
{
  "id": 3,
  "authToken": {
    "key": "60d644c69bf1e54225367ab1b65cf226e8e14c5a",
    "created": "07-07-2019 22:10:19 PM",
    "user": 3
  },
  "lastLogin": null,
  "isSuperuser": true,
  "username": "nirmokinds",
  "firstName": "Nirmala",
  "lastName": "Sari",
  "email": "admin@numria.com",
  "isStaff": true,
  "isActive": true,
  "dateJoined": "07-07-2019 20:08:38 PM",
  "groups": [],
  "userPermissions": []
}
```