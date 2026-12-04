# Third CEH question-bank review

Source: user-supplied MHTML fragment, complete numbered entries 5–239 (235 entries). A partial preceding explanation is not a complete source question.

## Results

- 106 exact normalized-text matches in the review branch before this import.
- 45 new independently written practice items, IDs 1473–1517.
- 84 remaining entries not imported in this pass: many overlap prior batches, others need additional semantic or answer-key review. The unimported remainder is not represented as exhaustively verified.
- Existing question 1067 clarified to identify a tautology from its actual behavior rather than arbitrary input.

## Additions

| Source number | Quiz ID | Learning objective |
|---:|---:|---|
| 9 | 1473 | Logic bomb |
| 10 | 1474 | Upstream DDoS scrubbing by a provider |
| 13 | 1475 | Confidentiality |
| 31 | 1476 | Replace vulnerable key protection with approved post-quantum mechanisms and assess whether data must be re-encrypted |
| 32 | 1477 | Identify and evaluate the practices actually in use |
| 46 | 1478 | Fern WiFi Cracker |
| 55 | 1479 | Teardrop |
| 56 | 1480 | Wireshark |
| 59 | 1481 | An overly sensitive detection threshold |
| 62 | 1482 | Mobile application management (MAM) |
| 64 | 1483 | Stolen-equipment assessment |
| 65 | 1484 | Anti-forensics |
| 67 | 1485 | External scanning |
| 85 | 1486 | Virtual patching |
| 86 | 1487 | Telnet |
| 98 | 1488 | Static firmware analysis |
| 112 | 1489 | Search and exfiltration |
| 113 | 1490 | Code signing |
| 117 | 1491 | Self-healing |
| 119 | 1492 | ldapsearch |
| 124 | 1493 | SMTP enumeration |
| 129 | 1494 | Dumpster diving |
| 131 | 1495 | Explicit written authorization and agreed scope |
| 133 | 1496 | Social networking site footprinting |
| 139 | 1497 | ms-sql-m |
| 145 | 1498 | UDP 137, UDP 138 and TCP 139 |
| 146 | 1499 | open or filtered |
| 147 | 1500 | Detect |
| 151 | 1501 | Follow TCP Stream |
| 157 | 1502 | Authentication bypass |
| 162 | 1503 | snmpwalk |
| 164 | 1504 | Information leakage |
| 168 | 1505 | Signature recognition |
| 183 | 1506 | Ping of Death |
| 190 | 1507 | Android Debug Bridge (ADB) |
| 191 | 1508 | Radio-frequency monitoring for interference and jamming |
| 200 | 1509 | A predictable community string and unrestricted management access |
| 205 | 1510 | Error message analysis |
| 207 | 1511 | Harvest now, decrypt later |
| 210 | 1512 | Risk assessment |
| 212 | 1513 | Application flaw |
| 215 | 1514 | Web parameter tampering |
| 228 | 1515 | Modbus TCP |
| 235 | 1516 | Risk management framework |
| 237 | 1517 | Information warfare |

## Technical notes

- FIN scan with no response is open or filtered, not necessarily filtered. See [Nmap](https://nmap.org/book/scan-methods-null-fin-xmas-scan.html).
- TCP 1434 is registered as ms-sql-m; a port assignment does not prove what process is actually listening. See [IANA](https://www.iana.org/assignments/service-names-port-numbers?search=1434).
- The archive's quantum-risk questions were separated into key-protection migration and harvest-now/decrypt-later concepts. See [NIST](https://www.nist.gov/cybersecurity-and-privacy/what-post-quantum-cryptography).
- Historical tools are described as such; weak source clues were replaced with self-contained learning objectives. The mobile-management item tests MAM capabilities, not a claim that MAM alone prevents root exploitation.

## Validation

Branch contains 1462 entries, 164 additions relative to main and 14 changed existing entries. All added questions have four distinct answer options and a key matching an option. No IDs removed or duplicated. No end-to-end browser run performed.
