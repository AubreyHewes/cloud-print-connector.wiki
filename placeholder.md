### File Format

The CUPS Connector config file is in JSON format, so it looks like this:

```
{
  "string_name": "value",
  "boolean_name": true,
  "integer_name": 123,
  "list_name": [
    "value0",
    "value1"
  ],
}
```

### Options

option | description
-------|------------
`cups_max_connections` | Limits the quantity of connections to the CUPS server.
`cups_connect_timeout` | How much patience to apply when opening a new connection to the CUPS server.
`cups_job_queue_size` | Limits the quantity of jobs queued in the CUPS server. Excess jobs wait in the connector queue.
`cups_printer_poll_interval` | The interval between checking the CUPS server for printer changes (state, PPD). When the connector is on the same host as the CUPS server, this value can safely be very small, say `10s`, to keep printer state updated in the Google Cloud Print cloud service.
`cups_printer_attributes` | CUPS printer attributes are converted to CDD tags. This can be used to remotely monitor a CUPS printer attribute via Google Cloud Print.

### Options unique to cloud printing

These are only used for "cloud" printing, ie non-local printing.

option | description
-------|------------
`xmpp_jid` | [XMPP JID](http://xmpp.org/extensions/xep-0029.html), the unique identifier of this connector on the XMPP connection. [XMPP is an open chat protocol](https://en.wikipedia.org/wiki/XMPP), used by the Google Cloud Print cloud service to notify the connector of a new print job.
`robot_refresh_token` | This token is used to authenticate HTTP requests and the XMPP conversation, to the Google Cloud Print cloud service. This token is like a password for the connector, so it's important that you treat it as such.
`user_refresh_token` | This token is used to authenticate automatic sharing requests to the Google Cloud Print cloud service. This token is a bit more sensitive than `robot_refresh_token`, as it can be used outside of the context of the connector.
`share_scope` | The group or user to automatically share printers with, indicated with an email address.
`proxy-name` | This is the name given to one instance of the connector. If you only have one connector, then the name can be anything. If you have more than one connector, be sure to give each connector a unique name.
`gcp_max_concurrent_downloads` | Limits the maximum quantity of job payloads (normally PDF file) to be downloaded at once. If you have a very busy print server, and have a fast Internet connection, then it might make sense to increase this value.