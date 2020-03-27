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