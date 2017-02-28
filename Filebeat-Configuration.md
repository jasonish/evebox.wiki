Filebeat can be configured to read the eve log file and send events to Logstash. It is not recommended to send the events directly to Elastic Search with filebeat as they won't be parsed as JSON documents and won't work as expected.

The following has been tested to work with Filebeat 5.2.1 and Logstash 5.2.1, but is probably not an optimal configuration.

Example /etc/filebeat/filebeat.yml:
```
filebeat:

  # Not sure if this is required, or a good default location is used.
  #registry_file: /var/lib/filebeat/registry

  prospectors:

    - paths:
        - /var/log/suricata/eve.json
      fields:
        type: eve
        
output:
  logstash:
    hosts:
      - logstash.hostname:5044
  # Uncomment console for debugging.
  #console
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