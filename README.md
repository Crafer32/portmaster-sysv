# portmaster-sysv

[Portmaster](https://safing.io) only ships a systemd service. This is the same service for **SysV init**, so it works on Linux without systemd.

```sh
sudo install -m 755 portmaster.init /etc/init.d/portmaster
sudo update-rc.d portmaster defaults
sudo service portmaster start
```

License: GPL-3.0
