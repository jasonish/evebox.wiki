## Filebeat Directly to Elastic Search

Tested with: Filebeat 7.4.2

Filebeat can be configured to send eve logs directly to Elastic Search. This is useful if you don't need extra processing by Logstash such as geoip lookups or user agent parsing. An example configuration for sending eve logs directly to Elastic Search could look like:
```
filebeat.inputs:
- type: log
  enabled: true
  paths:
    - /var/log/suricata/eve.json

  # Make the event the root object, instead of under the "json" key.
  json.keys_under_root: true

  # This is supposed to overwrite the filebeat root keys with the event root
  # keys, but it doesn't seem to overwite the "host" field.
  #
  # The host field is where Suricata stores the sensor_name.
  overwrite_keys: true

processors:
- timestamp:
    field: timestamp
    layouts:
      - "2006-01-02T15:04:05.999999-0700"

setup.template.settings:
  index.number_of_shards: 1
  #index.codec: best_compression
  #_source.enabled: false

output.elasticsearch:
  # Array of hosts to connect to.
  hosts: ["elasticsearch:9200"]
```
