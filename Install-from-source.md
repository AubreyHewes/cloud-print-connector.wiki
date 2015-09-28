## Summary

These instructions will result in sharing all printers on your CUPS server with Chrome, on the local subnet (mDNS broadcast domain) only. This is accomplished without creating/maintaining any config file.

If you need to share the printers with Google Cloud Print clients on Android, iOS, or Windows, or if you need to share the printers with clients not on the local subnet, then visit TODO after completing these steps.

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

You should now have two new binaries:
- `gcp-cups-connector`
 - shares CUPS printers
 - processes print jobs
 - runs for long periods of time
- `gcp-cups-connector-util`
 - create a new config file
 - upgrade a config file after a release
 - delete all printers
 - collect monitoring values

## Run the CUPS Connector

You will need a running CUPS server. The standard CUPS client configuration applies:
- [`/etc/cups/client.conf`](https://www.cups.org/documentation.php/doc-1.5/ref-client-conf.html)
- `~/.cups/client.conf`
- environment variables `CUPS_SERVER` and `CUPS_ENCRYPTION`

Run the connector:
```sh
$ connector
```

Ctrl-C will stop the connector. If any printers are installed on the CUPS server, then they should now be available locally via Google Cloud Print. Test this by printing to the newly available GCP printer(s) from a Chrome browser.