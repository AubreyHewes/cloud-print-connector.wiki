TODO: Make binaries available

Before running the connector, make sure that client libraries are available.

If your distro is based on Debian (Ubuntu, Raspbian, Mint, others) then this one-liner will get all dependencies:
```
$ sudo apt-get install libcups2 libavahi-client3 avahi-daemon
```

OpenSUSE 13.2:
```sh
$ sudo zypper install cups-libs libavahi-client3 avahi
```

The binaries don't work on Fedora currently, due to a difference in the name of `libcrypto.so`. Fedora can be used to [compile from source](Install-the-CUPS-Connector-from-source).

You will also need a running CUPS server. The standard CUPS configuration applies here:
- [`/etc/cups/client.conf`](https://www.cups.org/documentation.php/doc-1.5/ref-client-conf.html)
- `~/.cups/client.conf`
- environment variables `CUPS_SERVER` and `CUPS_ENCRYPTION`

Run the connector:
```sh
$ connector
```

If any printers are installed on the CUPS server, then they should now be available locally via Google Cloud Print. Test this by printing to the newly available GCP printer(s) from a GCP client, like the Chrome browser.