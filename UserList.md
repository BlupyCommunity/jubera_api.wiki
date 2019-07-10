### HTTP

```http
GET /api/UserList/?username={'username'} HTTP/1.1
Content-Type: application/json
Authorization: Token 6865295e8ff239a7518bdde33c03858a7bfaa982
Host: localhost:8003
```

### Response

```json
{
  "count": 2,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": 2,
      "authToken": {
        "key": "33d024e6e032ec45cb775c2b59a149ac08df5543",
        "created": "07-07-2019 20:08:50 PM",
        "user": 2
      },
      "lastLogin": null,
      "isSuperuser": false,
      "username": "nirmala",
      "firstName": "Nirmala",
      "lastName": "Solahudin",
      "email": "",
      "isStaff": true,
      "isActive": true,
      "dateJoined": "07-07-2019 20:08:50 PM",
      "groups": [],
      "userPermissions": []
    },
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
  ]
}
```