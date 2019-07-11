### HTTP

```http
POST /api/ProductUpdate/ HTTP/1.1
Content-Type: application/json
Authorization: Token 6865295e8ff239a7518bdde33c03858a7bfaa982
Host: localhost:8003
Content-Length: 179

{
  "id": 3,
  "created": "10-07-2019 21:09:16 PM",
  "updated": "10-07-2019 21:09:16 PM",
  "name": "Produk C1 AAA",
  "unit": "PAK",
  "salesPrice": 40000.00,
  "stock": 120
}
```

### Response

```json
{
  "id": 3,
  "created": "10-07-2019 21:09:16 PM",
  "updated": "11-07-2019 01:01:27 AM",
  "sku": "PRD-0000000003",
  "name": "Produk C1 AAA",
  "unit": "PAK",
  "salesPrice": "40000.00",
  "stock": 120
}
```