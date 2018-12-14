# SIEM Tactics, Techiques, and Procedures

## [Generic Use Cases](/TonyPhipps/SIEM/wiki/Generic-Use-Cases)

## Source-Specific Use Cases

| Endpoint Log-Based                            | Network Log-Based                                | Dual-Homed                                                |
| --------------------------------------------- | ------------------------------------------------ | --------------------------------------------------------- |
| [Virus Scan](/TonyPhipps/SIEM/wiki/VirusScan) | [Network IDS](/TonyPhipps/SIEM/wiki/Network-IDS) | [Email](/TonyPhipps/SIEM/wiki/Email)                      |
| [Windows](/TonyPhipps/SIEM/wiki/Windows)      | [Flow](/TonyPhipps/SIEM/wiki/Flow)               | [DHCP](/TonyPhipps/SIEM/wiki/DHCP)                        |
| [Sysmon](/TonyPhipps/SIEM/wiki/Sysmon)        |                                                  | [DNS](/TonyPhipps/SIEM/wiki/DNS)                          |
| [Host IDS](/TonyPhipps/SIEM/wiki/Host-IDS)    |                                                  | [Layer 3 Firewall](/TonyPhipps/SIEM/wiki/Layer3-Firewall) |
| [Web Proxy](/TonyPhipps/SIEM/wiki/Web-Proxy)  |                                                  | [Layer 7 Firewall](/TonyPhipps/SIEM/wiki/Layer7-Firewall) |

_Note: Assume that every use cases will require some tuning to eliminate false positives unique to the operating environment._

## [Detection Techniques](/TonyPhipps/SIEM/wiki/Detection-Techniques)

## Data Enrichment
- GeoIP/ASN Lookup
- Levenshtein Distance
- Shannon Entropy Scores
- String Lengths
- Top 1 Million Domains
- WHOIS Caching
- DNS Lookup
- Reverse-DNS Lookup
- Certificate Parsing
