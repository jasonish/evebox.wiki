```
filebeat:

  registry_file: /var/lib/filebeat/registry

  prospectors:

    - paths:
        - /var/log/suricata/eve.json
      fields:
        type: eve
        
output:
  logstash:
    hosts:
      - logstash.hostname:5044
  #console
```