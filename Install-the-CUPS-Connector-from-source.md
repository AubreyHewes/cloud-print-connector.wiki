## Get ready

### Linux

We regularly develop and test with Ubuntu 14.04. Release binaries are built with Debian 7 and Raspbian 7.

[Install Go](https://golang.org/doc/install). Don't use your distribution's package because it's either out of date, or will be soon. In particular, Go >= 1.4 is required to build. To check what version of Go you have:

```
$ go version
go version go1.5.1 linux/arm
```

Install a few dev packages. The connector uses:
- build tools to interface with C libraries [via cgo](https://golang.org/cmd/cgo/)
- [CUPS](http://www.cups.org/) to, you know, print
- [Net-SNMP](http://www.net-snmp.org/) to collect extra status info directly from printers
- [Avahi](http://avahi.org/) to announce it's presence via mDNS/DNS-SD
- [git](https://git-scm.com/) to clone the GitHub repository

If your distro is based on Debian (Ubuntu, Raspbian, Mint, others) then this one-liner will get all dependencies:
```
$ sudo apt-get install build-essential libcups2-dev libsnmp-dev libavahi-client-dev git
```

Fedora 22:
```sh
sudo dnf install gcc cups-devel avahi-devel net-snmp-devel
```

### OS X

Install XCode: https://itunes.apple.com/us/app/xcode/id497799835

Install the command line developer tools:

```
$ xcode-select --install
```

Accept the license agreement:

```
$ xcodebuild -license
```

### Other operating systems

It should work on any BSD, but no one has tried yet. If you try, let us know with GitHub issue.

The CUPS Connector is incompatible with Windows. Maybe some day.

## Build

```
$ go get github.com/google/cups-connector/...
```

You should now have four new binaries.

binary              | purpose
------------------- | -------
`connector`         | Runs for long periods of time, shares CUPS printers, processes print jobs.
`connector-init`    | Handy tool to create a new config file.
`connector-monitor` | Gathers various information about the running connector, reports results to stdout.
`connector-util`    | Tool to upgrade a config file after a release, delete all printers, future tasks.