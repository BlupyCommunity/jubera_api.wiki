### HTTP

```http
GET /api/SupplierList/?name=muzdha&supplierCode= HTTP/1.1
Content-Type: application/json
Authorization: Token 6865295e8ff239a7518bdde33c03858a7bfaa982
Host: localhost:8003
```

### Response

```json
{
  "count": 1,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": 1,
      "created": "10-07-2019 02:02:34 AM",
      "updated": "10-07-2019 02:02:34 AM",
      "supplierCode": "10000000PRD",
      "name": "Ibu. Muzdhalifa",
      "address": "Jl. Siska No. 34 Jakarta Selatan",
      "phone": "021 789 665"
    }
  ]
}
```