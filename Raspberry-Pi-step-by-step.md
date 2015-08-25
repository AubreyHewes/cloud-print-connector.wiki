**These instructions don't work yet, but I will update this line when the bug is fixed.**

Starting with a fresh [Raspbian installation](https://www.raspberrypi.org/downloads/raspbian/), here are the steps to install the CUPS Connector. This takes a few hours. Everything is performed from the shell, as the user `pi`.

##### Install required packages
```sh
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install build-essential git cups libcups2-dev libsnmp-dev libavahi-client-dev
```

##### Configure CUPS
Allow user `pi` to manage CUPS printers
```sh
sudo adduser pi lpadmin
```

The CUPS server is managed via the web browser. Allow CUPS remote administration
```sh
sudo cupsctl --remote-admin
```

Visit `https://IP-address-of-RPi:631`. Click "Administration", then click "Add Printer" to add your printer to the CUPS server.

##### Install the [Go programming language](https://golang.org/) version 1.4
```sh
cd
git clone https://go.googlesource.com/go go1.4
cd go1.4/src
git checkout go1.4.2
./all.bash
```

##### Install the Go programming language version 1.5 (this requires Go 1.4; [long story](https://docs.google.com/document/d/1OaatvGhEAq7VseQ9kkavxKNAfepWy2yhPUBs96FGV28/view))
```sh
cd
git clone https://go.googlesource.com/go go1.5
cd go1.5/src
git checkout go1.5
./all.bash
```

##### Configure Go
```sh
cd
echo ‘export GOPATH=$HOME/go’ >> .profile
echo ‘PATH="$PATH:$HOME/go1.5/bin:$GOPATH/bin"’ >> .profile
source .profile
```

##### "Get" the connector. Each tool requires a separate command
```sh
go get github.com/google/cups-connector/connector
go get github.com/google/cups-connector/connector-init
go get github.com/google/cups-connector/connector-monitor
go get github.com/google/cups-connector/connector-util
```

##### Initialize a config file (just follow the directions)
```sh
connector-init
```

##### /var/run/wtf???
The connector uses a socket file at `/var/run/cups-connector/monitor.sock` which means that you need to make sure that the directory `/var/run/cups-connector`

1. exists **and**
2. exists on boot, before the connector runs **and**
3. is writeable by the user/group that the connector will run as

*If you don't want to bother with all that*, then edit `cups-connector.config.json` (the config file you just created with `connector-init`) and change

```"monitor_socket_filename": "/var/run/cups-connector/monitor.sock",```

to

```"monitor_socket_filename": "/tmp/cups-connector-monitor.sock",```

##### Run the connector
```sh
connector
```

Now the connector is running in the current shell. To quit, ctrl-C. To run the connector "in the background"
```sh
connector &
```

The connector logs to to `/tmp/connector.INFO` (and others) by default. You can change that with the `-log_dir="/path/to/logs/directory"` flag.

##### Start on reboot
Edit `/etc/rc.local`, add these lines at the end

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

##### Update to a newer version
In order to get the freshest version of the connector, simply re-run these `go get` commands
```sh
go get github.com/google/cups-connector/connector
go get github.com/google/cups-connector/connector-init
go get github.com/google/cups-connector/connector-monitor
go get github.com/google/cups-connector/connector-util
```

Many releases include new features that require new configuration settings. You can automatically add these new settings with default values like this
```sh
connector-util -update-config-file
```