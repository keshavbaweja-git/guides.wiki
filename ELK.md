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

### Error encountered while saving visualization
```json
PUT <index_name>/_settings
{
  "index": {
    "blocks": {
      "read_only_allow_delete": "false"
    }
  }
}
```