# Raspberry Pi step-by-step

**These instructions don't work yet, but I will update this line when the bug is fixed.**

Starting with a fresh [Raspbian installation](https://www.raspberrypi.org/downloads/raspbian/), here are the steps to install the CUPS Connector. This takes a few hours. Everything is performed from the shell, as a non-root user (`pi` for example).

##### Install required packages
```sh
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install build-essential git cups libcups2-dev libsnmp-dev libavahi-client-dev
```

##### TODO setup CUPS

##### Install the [Go programming language](https://golang.org/)
```sh
cd
git clone https://go.googlesource.com/go go1.4
cd go1.4/src
git checkout go1.4.2
./all.bash
```

##### Install the version 1.5 of the Go programming language (this requires Go 1.4)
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
echo ‘GOPATH=$HOME/go’ >> .profile
echo ‘PATH="$HOME/go1.5/bin:$GOPATH/bin:$PATH"’ >> .profile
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

Logs to to `/tmp` by default, you can change that with the `-log_dir="/blah"` flag.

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
TODO

Many releases include new features that require new configuration settings. You can automatically set the defaults with `connector-util` like this
```sh
cd
connector-util -update-config-file
```