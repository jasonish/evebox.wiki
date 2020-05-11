A minimal Logstash configuration for reading events with Logstash and sending them directly to Elasticsearch.

```
input {
  file {
    path => "/var/log/suricata/eve.json"
    codec => "json"
    type => "eve"
  }
}

output {
  elasticsearch {
    hosts => "http://myserver:9200"
  }
}
```