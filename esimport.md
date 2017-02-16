# esimport

## Usage
```
$ ./evebox esimport -h
Usage: evebox import [options] /path/to/eve.json

Options:
      --bookmark                Enable bookmarking
      --bookmark-path string    Path to bookmark file
  -c, --config string           Configuration file
  -e, --elasticsearch string    Elastic Search URL
      --end                     Start at end of file
      --geoip-database string   Path to GeoIP (v2) database file
      --geoip-enabled           Enable/disable GeoIP lookups (default true)
      --index string            Elastic Search index prefix (default "evebox")
  -k, --no-check-certificate    Disable certificate check
      --oneshot                 One shot mode (exit on EOF)
  -p, --password string         Password
      --stdout                  Print events to stdout
  -u, --username string         Username
  -v, --verbose                 Verbose output
```

## Configuration File

The *esimport* command can use a YAML configuration file covering most of the command line arguments.

```
# The eve log file to read. Only one allowed.
input: /var/log/suricata/eve.json

# Elastic Search URL
elasticsearch: http://10.16.1.10:9200

# Elastic Search username and password.
#username: admin
#password: password

# Elastic Search index. -%{YYYY.MM.DD) will be appended, so this is just the
# prefix.
index: logstash

# Disable TLS certificate check.
#disable-certificate-check: true

# When no bookmark is present start reading at the end of the file.
end: true

bookmark: true
#bookmark-path: /var/tmp/eve.json.bookmark

# Change the amount of events to batch per bulk request.
#batch-size: 1000

geoip:
  # GeoIP is enabled by default if a database can be found.
  disabled: false

  # Path to the database, if not set some standard locations
  # are checked.
  #database: /some/path
```
