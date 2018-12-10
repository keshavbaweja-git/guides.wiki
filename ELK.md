### Get all indicies

```json
GET /_cat/indices?v
```

### Get all documents
```json
GET /<index_name>/_search
{
    "query": {
        "match_all": {}
    }
}
```