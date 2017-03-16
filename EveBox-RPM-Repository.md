## Stable Release Repository

**Note**: _Currently stable and development builds are the same. After the next release (0.6.0), the stable repository will track tagged releases only._

```
rpm -Uvh https://evebox.org/files/rpm/stable/evebox-release.noarch.rpm
yum install evebox
```

## Development Build Repository

```
cd /etc/yum.repos.d
curl -OL https://evebox.org/files/rpm/development/evebox-development.repo
yum install evebox
```