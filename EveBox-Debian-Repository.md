## Stable Release Repository

```
sudo apt-get install apt-transport-https wget
wget -qO - https://evebox.org/files/GPG-KEY-evebox | sudo apt-key add -
echo "deb http://files.evebox.org/evebox/debian stable main" | sudo tee /etc/apt/sources.list.d/evebox.list
sudo apt-get update
sudo apt-get install evebox
```

## Development Snapshot Repository

```
sudo apt-get install apt-transport-https wget
wget -qO - https://evebox.org/files/GPG-KEY-evebox | sudo apt-key add -
echo "deb http://files.evebox.org/evebox/debian unstable main" | sudo tee /etc/apt/sources.list.d/evebox-unstable.list
sudo apt-get update
sudo apt-get install evebox
```
