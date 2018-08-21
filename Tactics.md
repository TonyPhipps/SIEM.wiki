See [Analysis Types](https://github.com/TonyPhipps/SIEM/wiki/Analysis-Types) for further explanation.

All IOC/Tactics listed assume there will be some whitelisting required to eliminate false positives unique to any environment.

| Log Source    | IOC/Tactic                                                 | Analysis Type               | 
|---------------|------------------------------------------------------------|-----------------------------| 
| DHCP          | Systems with abnormal naming conventions                   | Basic Alert                 | 
| DNS           | Abnormal frequency of DNS queries                          | Threshold Alert             | 
| DNS           | Abnormal frequency of DNS query failures (RCODE:3)         | Threshold Alert             | 
| DNS           | Abnormal frequency off TXT queries (RCODE:16)              | Threshold Alert             | 
| DNS           | DNS queries to non-company servers                         | Basic Alert                 | 
| DNS           | Domain Generating Algorithm (DGA) Use                      | Shannon Entropy Score Alert | 
| DNS           | Newly-Registered Domains                                   | Aggregate Count             | 
| DNS           | OS update requests to non-company servers                  | Basic Alert                 | 
| DNS           | Requests to non-company servers                            | Basic Alert                 | 
| DNS           | Successful DNS resolution for “WPAD” domain                | Basic Alert                 | 
| DNS           | TXT queries with high entropy (RCODE:16)                   | Basic Alert                 | 
| DNS           | Typosquatting Company Domains                              | Levenshtein Score Alert     | 
| Email         | Abnormal SMTP useragents                                   | Rolling Whitelist Alert     | 
| Email         | Abnormal amount of outbound email                          | Threshold Alert             | 
| Email         | Domain Generating Algorithm (DGA) Use                      | Shannon Entropy Score Alert | 
| Email         | Inbound emails using internal email addresses              | Basic Alert                 | 
| Email         | Newly-Registered Domains                                   | Aggregate Count             | 
| Email         | Outbound emails using external email addresses             | Basic Alert                 | 
| Email         | SMTP from non-company mail servers                         | Basic Alert                 | 
| Email         | Typosquatting Company Domains                              | Levenshtein Score Alert     | 
| EndPoint Data | Trusted Certificate Authorities on endpoints               | Aggregate Count             | 
| Firewall      | Abnormal traffic from printers to servers/workstations     | Aggregate Count             | 
| Firewall      | Abnormal traffic from servers to workstations              | Aggregate Count             | 
| Firewall      | DNS (port 53) requests to non-company IP address           | Basic Alert                 | 
| Firewall      | DNS Tunneling over port 53                                 | Basic Alert                 | 
| Firewall      | NTP requests to non-company servers                        | Basic Alert                 | 
| Firewall      | OS update requests to non-company servers                  | Basic Alert                 | 
| Firewall      | Web requests directly to IP Address (versus domain names)  | Aggregate Count             | 
| Host IDS      | Newly-observed alerts                                      | Rolling Whitelist Alert     | 
| IDS           | Abnormal Expired Certificates                              | Aggregate Count             | 
| IDS           | Abnormal Self-Signed Certificates                          | Aggregate Count             | 
| IDS           | Abnormal certificate algorithms/sizes                      | Aggregate Count             | 
| IDS           | Abnormal certificates validity length (5y+)                | Aggregate Count             | 
| IDS           | Certificates with abnormal Common Name fields              | Aggregate Count             | 
| IDS           | Certificates with blank fields that are commonly filled    | Aggregate Count             | 
| IDS           | Certificates with invalid country codes / states           | Aggregate Count             | 
| NG Firewall   | Abnormal Expired Certificates                              | Aggregate Count             | 
| NG Firewall   | Abnormal Self-Signed Certificates                          | Aggregate Count             | 
| NG Firewall   | Abnormal certificate algorithms/sizes                      | Aggregate Count             | 
| NG Firewall   | Abnormal certificates validity length (5y+)                | Aggregate Count             | 
| NG Firewall   | Certificates with abnormal Common Name fields              | Aggregate Count             | 
| NG Firewall   | Certificates with blank fields that are commonly filled    | Aggregate Count             | 
| NG Firewall   | Certificates with invalid country codes / states           | Aggregate Count             | 
| Netflow       | Abnormal upload/download ratio                             | Threshold Alert             | 
| Netflow       | Long-running sessions                                      | Threshold Alert             | 
| Netflow       | Top number of sessions                                     | Aggregate Count             | 
| Network IDS   | Newly-observed alerts                                      | Rolling Whitelist Alert     | 
| Sysmon        | Newly-observed executables (1)                             | Rolling Whitelist Alert     | 
| Sysmon        | Newly-observed network connections (3)                     | Rolling Whitelist Alert     | 
| Sysmon        | Non-PowerShell process loading powershell DLLs (7)         | Rolling Whitelist Alert     | 
| Virus Scan    | Newly-observed alerts                                      | Rolling Whitelist Alert     | 
| Web-HTTP      | Abnormal HTTP Method counts per system in a time period    | Threshold Alert             | 
| Web-HTTP      | Abnormal URL Request Length                                | Aggregate Count             | 
| Web-HTTP      | Abnormal frequency of blocked web requests                 | Threshold Alert             | 
| Web-HTTP      | Abnormal ratio of HTTP GET/POST                            | Aggregate Count             | 
| Web-HTTP      | Abnormal useragent length                                  | Aggregate Count             | 
| Web-HTTP      | Domain Generating Algorithm (DGA) Use                      | Shannon Entropy Score Alert | 
| Web-HTTP      | HTTP over port 443 (https request with a /)                | Aggregate Count             | 
| Web-HTTP      | Newly-Registered Domains                                   | Aggregate Count             | 
| Web-HTTP      | Typosquatting Company Domains                              | Levenshtein Score Alert     | 
| Web-HTTP      | Uncommon Web Site Use – sites not in top 1 million list(s) | Aggregate Count             | 
| Web-HTTP      | Web domains accessed rolling whitelist                     | Rolling Whitelist Alert     | 
| Web-HTTP      | Web request unknown user agents                            | Basic Alert                 | 
| Web-HTTP      | Web requests directly to IP Address (versus domain names)  | Aggregate Count             | 
| Web-HTTP      | Web requests not originating from company proxy            | Basic Alert                 | 
| Web-HTTP      | X-Forwarded-For contains a non-trusted proxy address       | Basic Alert                 | 
| Windows       | Brute Force Attempts (4625)                                | Threshold Alert             | 
| Windows       | Clearing of Event Logs (1102)                              | Basic Alert                 | 
| Windows       | New Service Creation (7045)                                | Rolling Whitelist Alert     | 
| Windows       | Newly observed executable (4688)                           | Rolling Whitelist Alert     | 
| Windows       | Non-default PowerShell module use                          | Whitelist Alert             | 




_Special thanks to [DonatStudios.com](https://donatstudios.com/CsvToMarkdownTable) for their CsvToMarkdownTable tool._