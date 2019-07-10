### HTTP

```http
POST /api/SupplierUpdate/ HTTP/1.1
Content-Type: application/json
Authorization: Token 6865295e8ff239a7518bdde33c03858a7bfaa982
Host: localhost:8003
Content-Length: 231

{
  "id": 1,
  "created": "10-07-2019 02:02:34 AM",
  "updated": "10-07-2019 02:02:34 AM",
  "supplierCode": "10000000PRD",
  "name": "Ibu. Muzdhalifah",
  "address": "Jl. Siska No. 31 Jakarta Selatan",
  "phone": "021 789 66511"
}
```

### Response

```json
{
  "id": 1,
  "created": "10-07-2019 02:02:34 AM",
  "updated": "10-07-2019 02:02:04 AM",
  "supplierCode": "10000000PRD",
  "name": "Ibu. Muzdhalifah",
  "address": "Jl. Siska No. 31 Jakarta Selatan",
  "phone": "021 789 66511"
}
```