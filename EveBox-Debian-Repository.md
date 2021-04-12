## Stable Release Repository

```
sudo apt-get install wget gnupg apt-transport-https
wget -qO - https://evebox.org/files/GPG-KEY-evebox | sudo apt-key add -
echo "deb http://evebox.org/files/debian stable main" | sudo tee /etc/apt/sources.list.d/evebox.list
sudo apt-get update
sudo apt-get install evebox
```

## Development Snapshot Repository

```
sudo apt-get install wget gnupg apt-transport-https
wget -qO - https://evebox.org/files/GPG-KEY-evebox | sudo apt-key add -
echo "deb http://evebox.org/files/debian unstable main" | sudo tee /etc/apt/sources.list.d/evebox-unstable.list
sudo apt-get update
sudo apt-get install evebox
```

## Running

The packages setup EveBox to run with systemd. To set command line options, such as a configuation file, edit `/etc/default/evebox`.