### Get all indicies

```json
GET /_cat/indices?v
```

### Get count all documents
```json
POST <index_name>/_count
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
### Average of a field
```json
POST /<index_name>/_search?size=0
{
  "aggs": {
    "<agg_name>": {
      "avg": {
        "field": "<field_name>"
      }
    }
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