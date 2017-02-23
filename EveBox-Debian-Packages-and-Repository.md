Note that all packages are build directly out of the master branch as it is updated effectively making this more like nightly builds rather than release packages. As EveBox stabilizes and "stable/release" repository will be created.

## Just The Packages

https://bintray.com/jasonish/evebox-development-debian/evebox/_latestVersion#files

## Debian Stretch Repository Setup
```
echo "deb https://dl.bintray.com/jasonish/evebox-development-debian stretch main" | sudo tee -a /etc/apt/sources.list
```

## Debian Jessie Repository Setup
```
echo "deb https://dl.bintray.com/jasonish/evebox-development-debian jessie main" | sudo tee -a /etc/apt/sources.list
```