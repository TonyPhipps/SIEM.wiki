| Log Source    | IOC                                                          | Analysis Type               | Required Fields                 | 
|---------------|--------------------------------------------------------------|-----------------------------|---------------------------------| 
| Windows       | Clearing of Event Logs (1102)                                | Basic Alert                 | Event ID                        | 
| Windows       | New Service Creation (7045)                                  | Rolling Whitelist Alert     | Service Name, Command           | 
| Windows       | Brute Force Attempts (4625)                                  | Threshold Alert             | User                            | 
| SMTP          | Abnormal amount of outbound email                            | Threshold Alert             | Source Email, Destination Email | 
| SMTP          | Typosquatting Company Domains                                | Levenshtein Score Alert     | Source/Destination Domain       | 
| SMTP          | SMTP from non-company mail servers                           | Basic Alert                 | Source Address                  | 
| SMTP          | Domain Generating Algorithm (DGA) Use                        | Shannon Entropy Score Alert | Source/Destination Domain       | 
| SMTP          | Inbound emails using internal email addresses                | Basic Alert                 | Source Email, Destination Email | 
| SMTP          | Outbound emails using external email addresses               | Basic Alert                 | Source Email, Destination Email | 
| SMTP          | Abnormal SMTP useragents                                     | Rolling Whitelist Alert     | Source Useragent                | 
| HTTP          | Typosquatting Company Domains                                | Levenshtein Score Alert     | Request Domain                  | 
| HTTP          | Requests to IP Address (versus domain names)                 | Aggregate Count             | Destination Host                | 
| HTTP          | Web requests not originating from company proxy              | Basic Alert                 | Source Address                  | 
| HTTP          | Web domains accessed rolling whitelist                       | Rolling Whitelist Alert     | Destination Domain              | 
| HTTP          | Abnormal frequency of blocked web requests                   | Threshold Alert             | Destination Domain              | 
| HTTP          | Abnormal ratio of HTTP GET/POST                              | Aggregate Count             | HTTP Request Type               | 
| HTTP          | Web request unknown user agents                              | Basic Alert                 | Useragent                       | 
| HTTP          | Abnormal URL Request Length                                  | Aggregate Count             | Request URL                     | 
| HTTP          | Abnormal useragent length                                    | Aggregate Count             | Useragent                       | 
| HTTP          | HTTP over port 443 (https request with a /)                  | Aggregate Count             | Destination Port, Request URL   | 
| HTTP          | Abnormal certificate algorithms/sizes                        | Aggregate Count             | Algorithm, Key Size             | 
| HTTP          | Certificates with blank fields that are commonly filled      | Aggregate Count             | Issuer Certificate Fields       | 
| HTTP          | Abnormal Self-Signed Certificates                            | Aggregate Count             | Issuer, Subject                 | 
| HTTP          | Abnormal Expired Certificates                                | Aggregate Count             | Expiration Date                 | 
| HTTP          | Abnormal certificates validity length (5y+)                  | Aggregate Count             | Issue Date, Expiration Date     | 
| HTTP          | Certificates with invalid country codes / states             | Aggregate Count             | Issuer Certificate Fields       | 
| HTTP          | Domain Generating Algorithm (DGA) Use                        | Shannon Entropy Score Alert | Request Domain                  | 
| HTTP          | Uncommon Web Site Use – sites not in top 1 million list(s)   | Aggregate Count             | Request URL                     | 
| EndPoint Data | Trusted Certificate Authorities on endpoints                 | Aggregate Count             | Certificate Authority           | 
| DNS           | Typosquatting Company Domains                                | Levenshtein Score Alert     | Query                           | 
| DNS           | Abnormal frequency of DNS requests                           | Threshold Alert             | Source Address                  | 
| DNS           | Abnormal frequency of DNS lookup failures (NXDOMAIN RCODE:3) | Threshold Alert             | Response Code                   | 
| DNS           | Abnormal frequency off TXT requests (RCODE:16)               | Threshold Alert             | Response Code                   | 
| DNS           | Resolution requests to non-company DNS servers               | Basic Alert                 | Destination Address             | 
| DNS           | TXT type with high entropy (RCODE:16)                        | Basic Alert                 | Response Code, Response Content | 
| DNS           | Successful resolution for “WPAD”                             | Basic Alert                 | Response Content                | 
| DNS           | Domain Generating Algorithm (DGA) Use                        | Shannon Entropy Score Alert | Query                           | 

_Special thanks to [DonatStudios.com](https://donatstudios.com/CsvToMarkdownTable) for their CsvToMarkdownTable tool._