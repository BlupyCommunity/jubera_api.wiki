### HTTP

```http
POST /api/UserNew/ HTTP/1.1
Content-Type: application/json
Authorization: Token 6865295e8ff239a7518bdde33c03858a7bfaa982
Host: localhost:8003
Content-Length: 163

{
 "username": "nirmalasari",
 "password": "p@ssw0rd24",
 "is_superuser": false,
 "first_name": "Nirmala",
 "last_name": "Sari",
 "email": "nirmala@anugerah.com"
}
```

### Response

```json
{
  "id": 3,
  "authToken": {
    "key": "d377841929920633403b0e81a2daa73acd120be9",
    "created": "07-07-2019 20:08:38 PM",
    "user": 3
  },
  "lastLogin": null,
  "isSuperuser": false,
  "username": "nirmalasari",
  "firstName": "Nirmala",
  "lastName": "Sari",
  "email": "nirmala@anugerah.com",
  "isStaff": true,
  "isActive": true,
  "dateJoined": "07-07-2019 20:08:38 PM",
  "groups": [],
  "userPermissions": []
}
```