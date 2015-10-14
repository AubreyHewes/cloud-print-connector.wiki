## Why?

Running `gcp-cups-connector` without a config file:
- CUPS printers => GCP printers
- clients
 - Chrome/ChromeOS
- print via the local subnet
- no Internet connection required
- good for homes and small offices

Running `gcp-cups-connector` with a config file:
- CUPS printers => GCP printers
- clients
 - Chrome/ChromeOS
 - Android
 - [Windows](https://tools.google.com/dlpage/cloudprintdriver)
 - others that don't support local printing
- print, manage sharing, manage print jobs via the Google Cloud Print service
- reliable Internet connection required
- good for schools and enterprise

## Get started

Run the following command to create a config file called `gcp-cups-connector.config.json`:
```sh
$ gcp-cups-connector-util -init
```

To use the config file, run the connector. The `-config-filename` flag is optional; without it, the connector will look for a file named `gcp-cups-connector.config.json`:
```sh
$ gcp-cups-connector -config-filename gcp-cups-connector.config.json
```

## Config parameters

TODO