## Build

### "undefined: strings.Compare"
```
$ go get github.com/google/cups-connector/...
# github.com/google/cups-connector/lib
go/src/github.com/google/cups-connector/lib/deephash.go:50: undefined: strings.Compare
```

This happens when the Go compiler is older than 1.4. Many Linux distributions have a golang package, and most of them are way out of date, so don't bother. Use the latest version available from [golang.org](https://golang.org/doc/install).