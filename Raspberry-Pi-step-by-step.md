Starting with a fresh [Raspbian installation](https://www.raspberrypi.org/downloads/raspbian/), here are the steps to install the CUPS Connector. This takes a few hours. Everything is performed from the shell, as the user `pi`.

### Make sure the system is up to date
```sh
$ sudo apt-get update
$ sudo apt-get upgrade
```

### Setup CUPS

Install CUPS
```sh
$ sudo apt-get install cups
```

Allow user `pi` to manage CUPS printers
```sh
$ sudo adduser pi lpadmin
```

Enable CUPS configuration via the web interface
```sh
$ sudo cupsctl --remote-admin
```

Visit `https://IP-address-of-RPi:631`. Click "Administration", then "Add Printer" to add your printer to the CUPS server.

### Install Go

Since there aren't official binaries for the Raspberry Pi, you must either find unofficial binaries, or follow [these instructions](Build-Go-from-source) to build Go from source.

### Install the CUPS Connector

Follow [these directions](Install-the-CUPS-Connector-from-source).

### Run the CUPS Connector
```sh
$ connector
```

The connector is running in the current shell. Ctrl-C to quit. To run the connector in the background
```sh
$ connector &
```

The connector logs to to `/tmp/connector.INFO` (and others) by default.

### Start automatically on boot
Edit `/etc/rc.local`, add these lines at the end, just before `exit 0`

```sh
# CUPS Connector:
#   sleep:     hack to wait for the network interface to come up
#   su ... pi: run as user "pi"
#   --login:   environment similar to "pi" instead of "root"
#   --command: run this thing
#   &:         run the command "in the background"
sleep 60
su --login --command connector pi &
```