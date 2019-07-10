### HTTP

```http
POST /api/UserDetail/ HTTP/1.1
Content-Type: application/json
Authorization: Token 6865295e8ff239a7518bdde33c03858a7bfaa982
Host: localhost:8003
Content-Length: 27

{
  "username": "nirmo22s"
}
```

### Response

```json
{
  "id": 3,
  "authToken": {
    "key": "2cd8819e40e05171b2ce98332465c2d6269e201c",
    "created": "07-07-2019 23:11:23 PM",
    "user": 3
  },
  "lastLogin": null,
  "isSuperuser": false,
  "username": "nirmo22",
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