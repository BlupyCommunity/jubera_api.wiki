### HTTP

```http
POST /api/ProductNew/ HTTP/1.1
Content-Type: application/json
Authorization: Token 6865295e8ff239a7518bdde33c03858a7bfaa982
Host: localhost:8003
Content-Length: 78

{
    "name": "Produk C",
    "unit": "Dozen",
    "salesPrice": 40000,
    "stock": 120
}
```

### Response

```json
{
  "id": 4,
  "created": "10-07-2019 21:09:33 PM",
  "updated": "10-07-2019 21:09:33 PM",
  "sku": "PRD-0000000004",
  "name": "Produk C",
  "unit": "DOZEN",
  "salesPrice": "40000.00",
  "stock": 120
}
```