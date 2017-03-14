An up to date Docker image is maintained https://hub.docker.com/r/jasonish/evebox/ which can be pulled down with the following commands:

```
docker pull jasonish/evebox:latest
```

To connect to an Elastic Search running in a named container, the EveBox container can be started with a link to the Elastic Search container:

```
docker run -it -p 5636:5636 --link elasticsearch jasonish/evebox:latest
```

Or to connect to some other Elastic Search server:

```
docker run -it -p 5636:5636 jasonish/evebox:latest \
    -e http://elasticsearch.hostname.com:9200
```
