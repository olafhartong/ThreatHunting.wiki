### Description
Thanks to @rkovar for some of these actions

### Interaction
| field names | action | description |
| ------------- |:-------------:| :-----|
|src_ip, dst_ip, dst_host_name | iplocation | Search for the Geolocation of the IP / hostname|
|ssl_cert_sha1, ssl_cert_md5, ssl_cert_sha256|censys|Look up the field in the [Censys](http://censys.io) database|
|src_ip, dst_ip, dst_host_name|threatminerip|Look for the IP / hostname at [ThreatMiner](https://www.threatminer.org)|
|hash_sha256, hash_sha1, hash_md5, sha256|threatminerhash|Look for the hash at [ThreatMiner](https://www.threatminer.org)|
|dst_host_name|VirusTotalDomainInfo|Look for the hostname at [VirusTotal](https://virustotal.com)|
|src_ip, dst_ip|VirusTotalIPInfo|Look for the IP at [VirusTotal](https://virustotal.com)|
|hash_sha256, hash_sha1, hash_md5 sha256|virustotal_all|Look for the hash at [VirusTotal](https://virustotal.com)|
|src_ip, dst_ip, dst_host_name|ShodanGeneralSearch|Generic search for the IP/hostname at [Shodan](https://shodan.io)|
|src_ip, dst_ip, dst_host_name|ShodanIPInfo|Look for the IP/hostname at [Shodan](https://shodan.io)|
|*|github|Search the field at [GitHub](https://github.com)|
|src_ip, dst_ip, dst_host_name|urlquery|Search for the IP/hostname at [URLQuery](http://urlquery.net)|
|*|Google|[Google](http://www.google.com) for the field|