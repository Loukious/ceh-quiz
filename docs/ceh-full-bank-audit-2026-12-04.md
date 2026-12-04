# Full-bank quality audit — 2026-12-04

Scope: the 1,462-question review branch, including the 1,298 original records and 164 additions. All records were checked for data-level answer validity, unique IDs, empty fields, repeated options, and normalized duplicate stems. A broad semantic screening of question/answer pairs and targeted full-text inspection identified further faults. This is not an exhaustive independent technical verification of every distractor or every remaining question.

## Results

| Primary issue | Repaired |
|---|---:|
| wrong | 35 |
| ambiguous | 22 |
| malformed | 13 |
| missing | 14 |
| unscorable | 10 |
| outdated | 2 |
| Total | 96 |

All repairs preserve IDs and the existing single-answer schema. Ten previous entries could never be graded correctly because the app compares the selected option to the complete `correct` string. They were converted to self-contained single-best-answer questions rather than introducing unsupported multi-select behavior. Missing exhibits were replaced with original self-contained questions testing the identifiable topic; original unseen exhibits were not reconstructed.

## Repaired question IDs and replacement objectives

| ID | Primary issue | Corrected learning objective / key |
|---:|---|---|
| 26 | wrong | TShark |
| 134 | wrong | It hides the name from some network lists but does not prevent discovery or unauthorized access |
| 166 | wrong | Polymorphic virus |
| 189 | wrong | Disable or restrict anonymous access and require authenticated binds with access controls |
| 231 | wrong | Filtered |
| 424 | wrong | Prevent reuse of precomputed hashes across accounts |
| 427 | wrong | NTP |
| 611 | wrong | TShark |
| 634 | wrong | Polymorphic virus |
| 643 | wrong | No; use appropriate WPA authentication and encryption |
| 668 | wrong | TCP Maimon scan |
| 737 | wrong | Require authenticated access and enforce directory access-control rules |
| 756 | wrong | compmgmt.msc |
| 825 | wrong | Bob's private key |
| 826 | wrong | Key stretching |
| 837 | wrong | getsystem |
| 850 | wrong | Server response headers |
| 881 | wrong | RIPE NCC |
| 882 | wrong | Key escrow |
| 916 | wrong | Migrate vulnerable key protection to an approved post-quantum mechanism |
| 936 | wrong | MAC address forwarding table (CAM table) |
| 941 | wrong | When both the header conditions and the content condition match |
| 974 | wrong | Rotate the affected service-account credential to a strong managed secret and investigate ticket exposure |
| 1026 | wrong | Enable DHCP snooping for the relevant VLANs and trust only legitimate server-facing ports |
| 1177 | wrong | Maintain three copies on two media types with one off-site copy, including appropriately protected recovery copies |
| 1235 | wrong | Immutable storage with appropriate access controls |
| 1245 | wrong | Consistent IP fragment reassembly before inspection |
| 1290 | wrong | open or filtered |
| 716 | wrong | Domain names are being rotated; the management interface cannot be inferred |
| 990 | wrong | ARP poisoning |
| 1040 | wrong | The SOA MINIMUM field used in negative caching, subject to the SOA record's TTL |
| 1082 | wrong | Distributed denial-of-service tooling |
| 1094 | wrong | Padding messages to selected lengths |
| 1109 | wrong | It uses a legitimate system service capable of performing background transfers |
| 1179 | wrong | BITS job records and associated process, destination and account activity |
| 242 | ambiguous | Isolate the device and investigate its observed traffic |
| 344 | ambiguous | Range depends on frequency, power, antennas, environment and implementation |
| 389 | ambiguous | Data link layer |
| 468 | ambiguous | GNU Bash |
| 605 | ambiguous | GNU Bash |
| 635 | ambiguous | No; examine observed connections and contain the device according to risk |
| 658 | ambiguous | ARP discovery |
| 692 | ambiguous | The probe is classified as filtered; firewall statefulness is not established |
| 779 | ambiguous | Data link layer |
| 913 | ambiguous | They can hold connection resources open while the server waits for completion |
| 1078 | ambiguous | Mobile remote access trojan (RAT) |
| 1084 | ambiguous | ARP spoofing |
| 1115 | ambiguous | Zero-day exploit |
| 1233 | ambiguous | Session replay |
| 1334 | ambiguous | Race condition in token validation |
| 1344 | ambiguous | WPA3-only mode with SAE |
| 310 | ambiguous | Domain rotation |
| 707 | ambiguous | The destination uses the conventional SSH port, and 10.240.250.23 initiated the connection |
| 1123 | ambiguous | Treat it as suspicious and verify independently through official channels |
| 1228 | ambiguous | WPA3-Personal |
| 1252 | ambiguous | ip dhcp snooping vlan 10 |
| 1346 | ambiguous | Dictionary attack |
| 260 | malformed | Buffer overflow |
| 576 | malformed | Results about accounting within example.org excluding the marketing subdomain |
| 675 | malformed | Parse the returned HTML with an HTML parser |
| 777 | malformed | A hidden name does not provide authentication or encryption |
| 780 | malformed | Insecure direct object reference (IDOR) |
| 795 | malformed | The /28 spans 192.168.1.64 through 192.168.1.79 |
| 862 | malformed | Identify assets, scan, assess risk, remediate, verify, monitor |
| 908 | malformed | Incoming rate exceeds processing capacity |
| 928 | malformed | Use an HTML parser to extract href attributes |
| 945 | malformed | Resource exhaustion and denial of service |
| 1007 | malformed | Untrusted input can alter query logic executed with the application's database privileges |
| 614 | malformed | tcp.port == 21 |
| 1016 | malformed | --dbs |
| 354 | missing | XML external entity injection (XXE) |
| 573 | missing | Treat it as suspected phishing and verify through an official support channel |
| 574 | missing | Untrusted environment variable content could lead to unintended command execution |
| 680 | missing | Cross-site scripting can expose the session token |
| 741 | missing | -sV |
| 766 | missing | FIN, PSH and URG |
| 774 | missing | Buffer overflow |
| 785 | missing | Propagation depends on environment, antennas, frequency and transmit power |
| 788 | missing | -n |
| 835 | missing | Enumeration of available database names |
| 856 | missing | XXE |
| 949 | missing | Local account credential material and related secrets |
| 1012 | missing | Canonicalize input appropriately and enforce allowlisted access after decoding |
| 681 | missing | The database interprets the bound value as data, not query syntax |
| 905 | unscorable | A full copy of the requested DNS zone |
| 927 | unscorable | SFTP over SSH |
| 948 | unscorable | 2026010101 |
| 962 | unscorable | dig |
| 964 | unscorable | Dynamic ARP Inspection |
| 970 | unscorable | It uppercases passwords and hashes two independent seven-character halves using DES-based operations |
| 991 | unscorable | snmpwalk |
| 998 | unscorable | Restrict zone transfers to authorized secondary servers |
| 1075 | unscorable | DumpSec |
| 1085 | unscorable | UDP 137, UDP 138 and TCP 139 |
| 1009 | outdated | Npcap |
| 1332 | outdated | ntpdc |

## Remaining exact normalized duplicate pairs

These are retained for compatibility with existing question IDs and saved quiz progress. They can be merged or excluded from selection in a separate change.

- 967 / 1305
- 968 / 1268
- 978 / 1336
- 1020 / 1286
- 1076 / 1347
- 1096 / 1304
- 1130 / 1306
- 1172 / 1321
- 1176 / 1328
- 1192 / 1310

## Selected authoritative references

- [Wireshark: terminal-based TShark](https://www.wireshark.org/docs/wsug_html_chunked/AppToolstshark.html)
- [Nmap: ACK scan](https://nmap.org/book/scan-methods-ack-scan.html)
- [Nmap: FIN, NULL and Xmas scans](https://nmap.org/book/scan-methods-null-fin-xmas-scan.html)
- [Nmap: Maimon scan](https://nmap.org/book/scan-methods-maimon-scan.html)
- [RFC 5936: DNS AXFR](https://www.rfc-editor.org/rfc/rfc5936.html)
- [RFC 2308: DNS negative caching](https://www.rfc-editor.org/rfc/rfc2308.html)
- [IANA service registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
- [RIPE NCC service region](https://www.ripe.net/about-us/what-we-do/ripe-ncc-service-region/)
- [OWASP SQL injection prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)

## Final validation

- 1462 records and 1462 unique IDs.
- 0 invalid answer keys, exact duplicate options or empty fields.
- 10 exact normalized duplicate pairs retained.
- 96 records changed relative to the current main branch (the previous import PR was merged).
- No additional questions or removed IDs in this audit; all 1,462 existing records are retained.
- No browser end-to-end test performed. The remaining items may still contain semantic inaccuracies, ambiguous choices, or outdated assumptions; a complete individually sourced verification remains outstanding.
