## Run

### "4097 Error in the pull function"
```
$ connector
E0914 23:30:21.437047    8860 connector.go:33] Google Cloud Print CUPS Connector version DEV-linux
Google Cloud Print CUPS Connector version DEV-linux
E0914 23:30:24.203739    8860 connector.go:119] Ready to rock as proxy 'my-proxy'
Ready to rock as proxy 'my-proxy'
E0914 23:31:24.221903    8860 printermanager.go:207] Sync failed while calling GetPrinters(): Failed to call cupsDoRequest() [IPP_OP_CUPS_GET_PRINTERS]: Failed to connect to CUPS server /var/run/cups/cups.sock:631 because 4097 Error in the pull function.
```

Not sure why this happens, something to do with CUPS and TLS. If the connector is running on the same machine as the CUPS server, then a workaround is to simply not use TLS when talking to CUPS.

```
$ CUPS_ENCRYPTION=NEVER connector
```

Encryption can also be turned off in `/etc/cups/client.conf`.

## Build

### "undefined: strings.Compare"
```
$ go get github.com/google/cups-connector/...
# github.com/google/cups-connector/lib
go/src/github.com/google/cups-connector/lib/deephash.go:50: undefined: strings.Compare
```

This happens when the Go compiler is older than 1.4. Many Linux distributions have a golang package, and most of them are way out of date, so don't bother. Use the latest version available from [golang.org](https://golang.org/doc/install).