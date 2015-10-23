What is Google Cloud Print? (DONE)
- driverless printing
 - printer advertises all capabilities
 - print jobs are payload+ticket
 - payload format is an open standard like PDF, PS, PWG Raster
- local: fast, private
 - good for homes, SMBs
 - requires multicast, no isolation mode
 - mDNS, HTTP, opens random HTTP port for each printer
- cloud: authenticated, global
 - access to printer is tightly managed
 - gets around isolated subnets easily
 - requires reliable Internet connection
 - GCP, OAuth, XMPP, port numbers and protocols

What is a/the connector? (DONE)
- connects "traditional" printers to GCP
 - Chrome connector
 - CUPS connector
- adds features to printers
 - has more CPU/memory than many printers
 - can manage multiple printers in once place
 - is much easier to update than printer firmware

CUPS Connector setup, the easy way (DONE)
- you get local-only printing
- download binary
- install dependent libraries
- run without config file

CUPS Connector setup, with config file
- run gcp-cups-connector-init
- run gcp-cups-connector-util -upgrade-config-file after updates

CUPS Connector util
- connector-util
- connector-monitor

CUPS Connector config file (DONE)
- outline every parameter

Connector build (DONE)
- install go
- install dependent libraries
- go get blah

Common problems (DONE)

Getting support
- when/how to file a GitHub issue
- Chrome license users can get help at TODO