# portmaster-sysv

sysvinit script for [Portmaster](https://safing.io) (Safing) on distros without systemd, such as **Devuan**.

The official `.deb` only ships a systemd unit, so on Devuan the Portmaster window fails with
`systemctl: this system uses sysvinit, not systemd`: nothing starts `portmaster-core`, the service the window
connects to. This script starts it at boot with the same command as the official unit
(`packaging/linux/portmaster.service`).

## Install

```sh
sudo install -m 755 portmaster.init /etc/init.d/portmaster
sudo update-rc.d portmaster defaults
sudo service portmaster start
```

Then open the Portmaster window again.

Optional: `/etc/default/portmaster` with `LOGLEVEL=debug` (default `info`). Logs: `/var/lib/portmaster/log`.

## Remove

```sh
sudo service portmaster stop
sudo update-rc.d -f portmaster remove
sudo rm /etc/init.d/portmaster
```

## Differences from the systemd unit

- No sandboxing (`ProtectSystem`, capability limits…): sysvinit can't do that; the core runs as plain root.
- No automatic restart on failure (`Restart=on-failure`).
- On stop it runs `portmaster-core --recover-iptables`, like the unit's `ExecStopPost`.

## Tested

Start, stop, restart, status and `update-rc.d` in a Devuan Excalibur container with a stand-in for
`portmaster-core`. Not yet tested with the real Portmaster on a machine.

License: GPL-3.0.
