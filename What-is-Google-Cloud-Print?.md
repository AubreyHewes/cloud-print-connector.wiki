## Driverless printing
Most print systems require specific drivers for each printer. Finding drivers can be a chore; one driver doesn't work for all operating systems. Google Cloud Print can described concisely as "driverless printing".
- GCP printers describe themselves with JSON-encoded data structures.
- Clients submit print jobs with JSON-encoded data structures; payloads are PDF, Postscript or PWG Raster.

Printers and clients can communicate two different ways, each with pros and cons.

## Cloud
Printers that communicate via "the cloud" require an Internet connection to function properly:
- the GCP cloud service manages printers, print jobs and sharing
- to discover printers and create print jobs, clients must have explicit permission granted by the printer owner
- clients submit new print jobs with [an HTTPS request](https://developers.google.com/cloud-print/docs/appInterfaces#submit)
- printers listen for new print jobs on [an XMPP channel](https://developers.google.com/cloud-print/docs/rawxmpp) and [download payloads](https://developers.google.com/cloud-print/docs/proxyinterfaces#fetch) via HTTPS

In all, three network connections are created by the printer:
- accounts.google.com port 443; HTTPS for OAuth
- www.google.com port 443; HTTPS for the GCP API
- talk.google.com port 443; TLS-encapsulated XMPP

## Local