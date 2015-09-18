## Debian, Ubuntu, Raspbian, probably some others

We regularly develop and test with Ubuntu 14.04. Release binaries are built with Debian 7 and Raspbian 7.

[Install Go](https://golang.org/doc/install). Don't use your distribution's package because it's either out of date, or will be soon.

Install a few dev packages. The connector uses
- C build tools to interface with C libraries
- CUPS to, you know, print
- Net-SNMP to collect extra status info directly from printers
- Avahi to announce it's presence via mDNS/DNS-SD

```
$ sudo apt-get install build-essential libcups2-dev libsnmp-dev libavahi-client-dev
```

Now get the connector.

```
$ go get github.com/google/cups-connector/...
```

## OS X

TODO