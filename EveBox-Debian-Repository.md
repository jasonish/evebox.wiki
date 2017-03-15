## Stable Release Repository

```
sudo apt-get install apt-transport-https
wget -qO - https://evebox.org/files/GPG-KEY-evebox | sudo apt-key add -
echo "deb https://files.evebox.org/evebox/debian stable main" | sudo tee /etc/apt/sources.list.d/evebox.list
```

## Development Snapshot Repository

```
sudo apt-get install apt-transport-https
wget -qO - https://evebox.org/files/GPG-KEY-evebox | sudo apt-key add -
echo "deb https://files.evebox.org/evebox/debian unstable main" | sudo tee /etc/apt/sources.list.d/evebox-unstable.list
```

Note that all packages are build directly out of the master branch as it is updated effectively making this more like nightly builds rather than release packages. As EveBox stabilizes and "stable/release" repository will be created.

## Just The Packages

https://evebox.org/files/debian/pool/main/e/evebox/

## Repository Setup
```
sudo apt-get install apt-transport-https
```
```
wget -qO - https://evebox.org/files/GPG-KEY-evebox | sudo apt-key add -
```
```
echo "deb https://files.evebox.org/evebox/debian unstable main" | sudo tee /etc/apt/sources.list.d/evebox-unstable.list
```
```
sudo apt-get update && sudo apt-get install evebox
```
