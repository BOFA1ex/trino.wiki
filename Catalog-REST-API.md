### Query Catalog List

`GET /v1/catalog`
```json
[
   "catalog_0",
   "catalog_1",
   "catalog_2",
   "catalog_3"
]
```

### Create Catalog

`POST /v1/catalog/{catalogName}`
```json
{
   "connection-url": "jdbc:postgresql://127.0.0.1/postgres",
   "connection-user": "",
   "connection-password": ""
}
```

### Delete Catalog
`DELETE /v1/catalog/{catalogName}`