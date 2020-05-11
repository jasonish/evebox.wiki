This is an example Filebeat configuration for sending Suricata events directly to Elasticsearch. The Filebeat index template will be used.
```logstash.conf
input {
  file {
    path => "/var/log/suricata/eve.json"
    codec => "json"
    type => "eve"
  }
}

output {
  #stdout {
  #  codec => "rubydebug"
  #}
  elasticsearch {
    hosts => "http://elasticsearch:9200"
  }
}
```
Example usage:
```
./bin/logstash -f logstash.conf
```