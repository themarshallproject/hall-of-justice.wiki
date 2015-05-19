Welcome to the hall-of-justice wiki!


## DB improvements

Maybe create an index on tags? The following increases speed, though we aren't exposing queries on tags except via Elasticsearch...

```sql
CREATE INDEX tags_idx ON cjdata_dataset USING GIN(tags);
```