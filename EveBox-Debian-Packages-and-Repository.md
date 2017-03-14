Note that all packages are build directly out of the master branch as it is updated effectively making this more like nightly builds rather than release packages. As EveBox stabilizes and "stable/release" repository will be created.

## Just The Packages

https://evebox.org/files/debian/pool/main/e/evebox/

## Repository Setup
```
sudo apt-get install apt-transport-https
```
```
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv 5BCF00E8E6530A4A
```
```
echo "deb https://dl.bintray.com/jasonish/evebox-development-debian unstable main" | sudo tee /etc/apt/sources.list.d/evebox-unstable.list
```
```
sudo apt-get update && sudo apt-get install evebox
```
