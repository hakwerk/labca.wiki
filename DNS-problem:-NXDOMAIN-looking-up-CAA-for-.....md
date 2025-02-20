On one of my instances I suddenly could no longer renew certificates. Looking at the boulder logs I got this error: "dns :: DNS problem: NXDOMAIN looking up CAA for local - check that a DNS record exists for this domain"
As I had changed nothing in my DNS records and it had been working before, I looked at my PiHole that had very recently been updated automatically. At <my pihole>/admin/settings/all I saw that the setting dns.domainNeeded was enabled even though the default should be disabled. I do have a top level domain for "local" configured in my underlying DNS server, without any CAA records. That is sufficient for passing the CAA check.

![image](https://github.com/user-attachments/assets/630cdc9f-d372-455b-a2ee-a79cd818b159)

But now PiHole decided to not forward queries for that top level domain anymore. After unchecking that option, I saw in the logs that the query was again forwarded to my PowerDNS server and I could renew my certificates again!

Something else to check for all people having issues with CAA...


