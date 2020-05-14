## Get a template by name
```
curl http://localhost:9200/_template/logstash
```

## List all templates
```
curl http://localhost:9200/_cat/templates
```

## List indices
```
curl http://localhost:9200/_cat/indices
curl http://localhost:9200/_cat/indices/logstash*
```

## Mapping for an index
```
curl http://localhost:9200/logstash-2020.05.14/_mapping
```