See [Analysis Types](https://github.com/TonyPhipps/SIEM/wiki/Analysis-Types) for further explanation.

All IOC/Tactics listed assume there will be some whitelisting required to eliminate false positives unique to any environment.

| Log Source    | IOC/Tactic                                                 | Analysis Type               | 
|---------------|------------------------------------------------------------|-----------------------------| 
| DNS           | Typosquatting Company Domains                              | Levenshtein Score Alert     | 
| DNS           | Abnormal frequency of DNS queries                          | Threshold Alert             | 
| DNS           | Abnormal frequency of DNS query failures (RCODE:3)         | Threshold Alert             | 
| DNS           | Abnormal frequency off TXT queries (RCODE:16)              | Threshold Alert             | 
| DNS           | DNS queries to non-company servers                         | Basic Alert                 | 
| DNS           | TXT queries with high entropy (RCODE:16)                   | Basic Alert                 | 
| DNS           | Successful DNS resolution for “WPAD” domain                | Basic Alert                 | 
| DNS           | Domain Generating Algorithm (DGA) Use                      | Shannon Entropy Score Alert | 
| DNS           | Newly-Registered Domains                                   | Aggregate Count             | 
| EndPoint Data | Trusted Certificate Authorities on endpoints               | Aggregate Count             | 
| Firewall      | DNS Tunneling over port 53                                 | Basic Alert                 | 
| Firewall      | Web requests directly to IP Address (versus domain names)  | Aggregate Count             | 
| HTTP          | Typosquatting Company Domains                              | Levenshtein Score Alert     | 
| HTTP          | Web requests directly to IP Address (versus domain names)  | Aggregate Count             | 
| HTTP          | Web requests not originating from company proxy            | Basic Alert                 | 
| HTTP          | Web domains accessed rolling whitelist                     | Rolling Whitelist Alert     | 
| HTTP          | Abnormal frequency of blocked web requests                 | Threshold Alert             | 
| HTTP          | Abnormal ratio of HTTP GET/POST                            | Aggregate Count             | 
| HTTP          | Web request unknown user agents                            | Basic Alert                 | 
| HTTP          | Abnormal URL Request Length                                | Aggregate Count             | 
| HTTP          | Abnormal useragent length                                  | Aggregate Count             | 
| HTTP          | HTTP over port 443 (https request with a /)                | Aggregate Count             | 
| HTTP          | Abnormal certificate algorithms/sizes                      | Aggregate Count             | 
| HTTP          | Certificates with blank fields that are commonly filled    | Aggregate Count             | 
| HTTP          | Abnormal Self-Signed Certificates                          | Aggregate Count             | 
| HTTP          | Abnormal Expired Certificates                              | Aggregate Count             | 
| HTTP          | Abnormal certificates validity length (5y+)                | Aggregate Count             | 
| HTTP          | Certificates with invalid country codes / states           | Aggregate Count             | 
| HTTP          | Domain Generating Algorithm (DGA) Use                      | Shannon Entropy Score Alert | 
| HTTP          | Uncommon Web Site Use – sites not in top 1 million list(s) | Aggregate Count             | 
| HTTP          | Newly-Registered Domains                                   | Aggregate Count             | 
| HTTP          | X-Forwarded-For contains a non-trusted proxy address       | Basic Alert                 | 
| HTTP          | Abnormal HTTP Method counts per system in a time period    | Threshold Alert             | 
| SMTP          | Abnormal amount of outbound email                          | Threshold Alert             | 
| SMTP          | Typosquatting Company Domains                              | Levenshtein Score Alert     | 
| SMTP          | SMTP from non-company mail servers                         | Basic Alert                 | 
| SMTP          | Domain Generating Algorithm (DGA) Use                      | Shannon Entropy Score Alert | 
| SMTP          | Inbound emails using internal email addresses              | Basic Alert                 | 
| SMTP          | Outbound emails using external email addresses             | Basic Alert                 | 
| SMTP          | Abnormal SMTP useragents                                   | Rolling Whitelist Alert     | 
| SMTP          | Newly-Registered Domains                                   | Aggregate Count             | 
| Windows       | Clearing of Event Logs (1102)                              | Basic Alert                 | 
| Windows       | New Service Creation (7045)                                | Rolling Whitelist Alert     | 
| Windows       | Brute Force Attempts (4625)                                | Threshold Alert             | 




_Special thanks to [DonatStudios.com](https://donatstudios.com/CsvToMarkdownTable) for their CsvToMarkdownTable tool._