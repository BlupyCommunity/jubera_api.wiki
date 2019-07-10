### HTTP

```http
POST /api/UserLogin/ HTTP/1.1
Content-Type: application/json
Host: localhost:8003
Content-Length: 51

{
  "username": "admin",
  "password": "p@ssw0rd24"
}
```

### Response

```json
{
  "id": 1,
  "authToken": {
    "key": "6865295e8ff239a7518bdde33c03858a7bfaa982",
    "created": "07-07-2019 18:06:39 PM",
    "user": 1
  },
  "lastLogin": null,
  "isSuperuser": true,
  "username": "admin",
  "firstName": "",
  "lastName": "",
  "email": "admin@kartikastreet.com",
  "isStaff": true,
  "isActive": true,
  "dateJoined": "07-07-2019 18:06:32 PM",
  "groups": [],
  "userPermissions": []
}
```