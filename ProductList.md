### HTTP

```http
GET /api/ProductList/?name=Produk%20C&sku=PRD-0000000003 HTTP/1.1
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
  "count": 1,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": 3,
      "created": "10-07-2019 21:09:16 PM",
      "updated": "10-07-2019 21:09:16 PM",
      "sku": "PRD-0000000003",
      "name": "Produk C",
      "unit": "PAK",
      "salesPrice": "40000.00",
      "stock": 120
    }
  ]
}
```