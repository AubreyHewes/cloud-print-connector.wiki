These instructions assume you already have a working CUPS server running on your Raspberry Pi.
If not this howto may help you. https://samhobbs.co.uk/2014/07/raspberry-pi-print-scanner-server

Install dependencies:
```
sudo apt-get update
```
```
sudo apt-get install libcups2 libavahi-client3 avahi-daemon
```
Download and extract binaries:
```
wget https://github.com/google/cups-connector/releases/download/2015.10.05/gcp-cups-connector-rpi-jessie-2015.10.05.tar.gz
```
```
tar -xzvf gcp-cups-connector-rpi-jessie-2015.10.05.tar.gz
```
Create an unprivileged gcp system user:
```
sudo useradd -s /usr/sbin/nologin -r -M gcp
```
Create /opt/gcp_cups_connector:
```
sudo mkdir /opt/gcp_cups_connector
```
Move the binaries to /opt/gcp_cups_connector:
```
sudo mv ~/cups-connector/gcp-cups-connector /opt/gcp_cups_connector
```
```
sudo mv ~/cups-connector/gcp-cups-connector-util /opt/gcp_cups_connector
```
Make sure the binaries are executable:
```
sudo chmod 755 /opt/gcp_cups_connector/gcp-cups-connector
```
```
sudo chmod 755 /opt/gcp_cups_connector/gcp-cups-connector-util
```
Change the owner of the binaries to gcp:
```
sudo chown gcp:gcp /opt/gcp_cups_connector/gcp-cups-connector
```
```
sudo chown gcp:gcp /opt/gcp_cups_connector/gcp-cups-connector-util
```
Delete unneeded folder:
```
rmdir ~/cups-connector
```
Write the systemd gcp service file:
```
printf '[Unit]
Description=Google Cloud Print CUPS Connector
After=printer.target network.target multi-user.target

[Service]
ExecStart=/opt/gcp_cups_connector/gcp-cups-connector -config-filename /etc/gcp_cups_connector/gcp-cups-connector.config.json
Restart=on-abort
User=gcp
Group=gcp

[Install]
WantedBy=multi-user.target' > gcp.service
```
Move the gcp service file to /etc/systemd/system:
```
sudo mv ~/gcp.service /etc/systemd/system
```
Change the file permissions of the gcp service file:
```
sudo chmod 664 /etc/systemd/system/gcp.service
```
Change the owner of the gcp service file to root:
```
sudo chown root:root /etc/systemd/system/gcp.service
```
Make a gcp config:
```
/opt/gcp_cups_connector/gcp-cups-connector-util -init
```
Make /etc/gcp_cups_connector:
```
sudo mkdir /etc/gcp_cups_connector
```
Move the gcp config to /etc/gcp_cups_connector:
```
sudo mv ~/gcp-cups-connector.config.json /etc/gcp_cups_connector
```
Change the file permissions of the gcp config:
```
sudo chmod 660 /etc/gcp_cups_connector/gcp-cups-connector.config.json
```
Change the owner of the gcp config to gcp:
```
sudo chown gcp:gcp /etc/gcp_cups_connector/gcp-cups-connector.config.json
```
Enable the gcp systemd service:
```
sudo systemctl enable gcp
```
Reboot your Raspberry Pi and enjoy!!!
