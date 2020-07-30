An up to date Docker image is maintained https://hub.docker.com/r/jasonish/evebox/ which can be pulled down with the following commands:

```
docker pull jasonish/evebox:latest
```

To run EveBox in Docker against an Elasticsearch server:

```
docker run -it -p 5636:5636 jasonish/evebox:latest \
    -e http://elasticsearch.hostname.com:9200
```
