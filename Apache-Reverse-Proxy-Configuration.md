An example Apache reverse proxy configuration:
```
<Location "/evebox">
	ProxyPass http://localhost:5636
</Location>

ProxyPassReverse /(.*) http://localhost:5636/(.*)
```