It is assumed that:

1. system user/group "gcp" exists
2. gcp-cups-connector is located at /opt/gcp_cups_connector/gcp-cups-connector
3. gcp user has execute rights to /opt/gcp_cups_connector/gcp-cups-connector
4. cups-connector.config.json is located at /etc/gcp_cups_connector/cups-connector.config.json
5. gcp user has read rights to /etc/gcp_cups_connector/cups-connector.config.json

Create gcp.service file
```bash
vi /etc/systemd/system/gcp.service
```

```bash
[Unit]
Description=Google Cloud Print CUPS Connector
Documentation="https://github.com/google/cups-connector/wiki/Systemd"
After=printer.target network.target multi-user.target

[Service]
ExecStart=/opt/gcp_cups_connector/gcp-cups-connector -config-filename /etc/gcp_cups_connector/cups-connector.config.json
Restart=on-abort
User=gcp
Group=gcp

[Install]
WantedBy=multi-user.target
```

Change file permissions
```bash
chmod 644 /etc/systemd/system/gcp.service
```

To enable Google Cloud Print CUPS Connector service

```bash
systemctl enable gcp
```

To start Google Cloud Print CUPS Connector service
```bash
systemctl start gcp
```

To check the status of the Google Cloud Print CUPS Connector service
```bash
systemctl status gcp
```