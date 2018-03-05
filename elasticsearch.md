## [REST API](https://www.elastic.co/guide/en/elasticsearch/reference/current/_exploring_your_cluster.html)
### check the cluster health
```
GET /_cat/health?v
```
### Get a list of nodes in our cluster
```
GET /_cat/nodes?v
```
### List all indices
```
curl -XGET 'localhost:9200/_cat/indices?v&pretty'
```

### Delete special index
```
curl -XDELETE 'localhost:9200/{index_name}?pretty'
```