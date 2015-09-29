Example of the systemd service file

/etc/systemd/system/gcp.service


```bash
[Unit]
Description=Google Cloud Print CUPS Connector
After=printer.target

[Service]
ExecStart=/opt/gcp_cups_connector/gcp-cups-connector -config-filename /etc/gcp_cups_connector/cups-connector.config.json
Restart=on-abort
User=gcp
Group=gcp

[Install]
WantedBy=multi-user.target
```


There are few assumptions here:

1. system user/group "gcp" exists
2. gcp-cups-connector is located at /opt/gcp_cups_connector/gcp-cups-connector
3. gcp user has execute rights to /opt/gcp_cups_connector/gcp-cups-connector
4. cups-connector.config.json is located at /etc/gcp_cups_connector/cups-connector.config.json
5. gcp user has read rights to /etc/gcp_cups_connector/cups-connector.config.json