## Linux

We regularly develop and test with Ubuntu 14.04. Release binaries are built with Debian 7 and Raspbian 7.

[Install Go](https://golang.org/doc/install). Don't use your distribution's package because it's either out of date, or will be soon. In particular, Go >= 1.4 is build.

Install a few dev packages. The connector uses:
- build tools to interface with C libraries [via cgo](https://golang.org/cmd/cgo/)
- [CUPS](http://www.cups.org/) to, you know, print
- [Net-SNMP](http://www.net-snmp.org/) to collect extra status info directly from printers
- [Avahi](http://avahi.org/) to announce it's presence via mDNS/DNS-SD

If your distro is based on Debian, this one-liner will do:
```
$ sudo apt-get install build-essential libcups2-dev libsnmp-dev libavahi-client-dev
```

Now get the CUPS Connector, and we're done.

```
$ go get github.com/google/cups-connector/...
```

## OS X

Install XCode: https://itunes.apple.com/us/app/xcode/id497799835

Install the command line developer tools:

```
$ xcode-select --install
```

Accept the license agreement:

```
$ xcodebuild -license
```

Now get the CUPS Connector, and we're done.

```
$ go get github.com/google/cups-connector/...
```

## Other operating systems

The CUPS Connector won't build on Windows. Maybe some day.

It should work on any BSD, but no one has tried yet. If you try, let us know with GitHub issue.