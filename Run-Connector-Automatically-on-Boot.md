# Systems using Systemd (including Ubuntu 15 and later, and Raspbian)

It is assumed that:

1. system user/group `cloud-print-connector` exists
2. `gcp-cups-connector` is located at `/opt/cloud-print-connector/gcp-cups-connector`
3. `cloud-print-connector` user has execute rights to `/opt/cloud-print-connector/gcp-cups-connector`
4. `gcp-cups-connector.config.json` is located at `/opt/cloud-print-connector/gcp-cups-connector.config.json`
5. `cloud-print-connector` user has read rights to `/opt/cloud-print-connector/gcp-cups-connector.config.json`

Create a `cloud-print-connector.service` file with the following contents:

```sh
[Unit]
Description=Google Cloud Print Connector
Documentation="https://github.com/google/cloud-print-connector"
After=cups.service avahi-daemon.service network-online.target
Wants=cups.service avahi-daemon.service network-online.target

[Service]
ExecStart=/opt/cloud-print-connector/gcp-cups-connector -config-filename /opt/cloud-print-connector/gcp-cups-connector.config.json
Restart=on-failure
User=cloud-print-connector

[Install]
WantedBy=multi-user.target
```

Install the cloud-print-connector.service file:

    sudo install -o root -m 0664 cloud-print-connector.service /etc/systemd/system

Enable Google Cloud Print CUPS Connector service:

    sudo systemctl enable cloud-print-connector.service

Start Google Cloud Print CUPS Connector service:

    sudo systemctl start cloud-print-connector.service

Check the status of the Google Cloud Print CUPS Connector service:

    sudo systemctl status cloud-print-connector.service

Stop the Google Cloud Print CUPS Connector service:

    sudo systemctl stop cloud-print-connector.service

# Systems using Upstart (including Ubuntu 14 and earlier)
Create an unprivileged gcp system user:

    sudo useradd -s /usr/sbin/nologin -r -M gcp

Change the owner of the binaries to gcp:

    sudo chown gcp:gcp /opt/gcp_cups_connector/gcp-cups-connector
    sudo chown gcp:gcp /opt/gcp_cups_connector/gcp-cups-connector-util

Change the owner of the gcp config to gcp:

    sudo chown gcp:gcp /etc/gcp_cups_connector/gcp-cups-connector.config.json

Create a file `/etc/init/gcp.conf` with the following contents:

```sh
description "Google Cloud Print daemon to forward requests to CUPS"
author      "LinuxLover <linux@klomp.ca>"

start on (local-filesystems and net-device-up and started cups)
stop on runlevel [!2345]

respawn
exec su -l -s /bin/sh -c "/opt/gcp_cups_connector/gcp-cups-connector -config-filename /etc/gcp_cups_connector/gcp-cups-connector.config.json" gcp
```

# Other Systems

Add the following lines to `/etc/rc.local` just before the `exit 0` line at the end.  Note that this assumes gcp-cups-connector is installed at /home/pi/cups-connector/gcp-cups-connector.

```sh
# CUPS Connector:
#   sleep:                                      hack to wait for the network interface to come up
#   su ... pi:                                  run as user "pi"
#   --login:                                    environment similar to "pi" instead of "root"
#   --command:                                  run this thing
#   /home/pi/cups-connector/gcp-cups-connector: thing to run
#   &:                                          run the command "in the background"
sleep 60
su --login --command /home/pi/cups-connector/gcp-cups-connector pi &
```
