## Filebeat Directly to Elastic Search

Filebeat can be configured to send eve logs directly to Elastic Search. This is useful if you don't need extra processing by Logstash such as geo-ip looks or user agent parsing. An example configuration for sending eve logs directly to Elastic Search could look like:
```
filebeat.prospectors:
- input_type: log
  paths:
    - /var/log/suricata/eve.json
  json.keys_under_root: true

#name: macos

output.elasticsearch:
  hosts: ["10.16.1.10:9200"]

#logging.level: debug
```

## Filebeat to Elastic Search via Logstash

Filebeat can also be configured to send logs to Logstash which can do further processing of the events before sending to Elastic Search.

Example /etc/filebeat/filebeat.yml:
```
filebeat:

  prospectors:

    - input_type: log
      paths:
        - /var/log/suricata/eve.json

output:
  logstash:
    hosts:
      - logstash.hostname:5044
```

And then Logstash will need the **beats** input plugin configured to listen on port 5044:
```
input {
    beats {
        port => 5044
        codec => json
    }
}
```