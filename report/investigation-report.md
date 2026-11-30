# Mobile Scam Evidence Triage and Preservation

**Independent Digital Forensics Research Project**  
**Examination Date:** November 30, 2026  
**Evidence Examined:** Three publicly available mobile-message extracts

## 1. Executive Summary

This project examined three redacted mobile-message records obtained from the public `cw-l/message-corpus` repository. The purpose was to identify indicators of suspected consumer fraud, examine suspicious URL structures, and document evidence-handling procedures.

The examination identified three messages involving alleged parcel delivery problems, toll-payment demands, and customs clearance issues.

All three messages contained URLs with potentially misleading hostname or path components. Two messages used sender identifiers beginning with `+212`, although this does not establish common authorship.

The findings are consistent with suspected phishing and impersonation attempts. No conclusions were reached regarding actual sender identities, victim interactions, or financial losses.

## 2. Evidence Sources and Integrity

The evidence consisted of three redacted JSON files containing a recorded UTC timestamp, sender identifier, and message body.

**Source repository:** https://github.com/cw-l/message-corpus

| Evidence| Filename      | Size      | SHA-256                                                            |
|---------|---------------|-----------|--------------------------------------------------------------------|
| E001    | sample01.json | 585 bytes | `83A456642AA7FDE2CEE8019C12C3FECC845F3450C62DDAA8334AE167D5A9E3E6` |
| E002    | sample02.json | 762 bytes | `502CDEC7819B00B6994BE9026EB251546676789E22C38429DA8594AAA8E40FA6` |
| E003    | sample03.json | 853 bytes | `ECEA6D815EDFF3C086272A27F1AFDC825980B00DE7FA9F0C1648CCC99AA36775` |

The files were downloaded using PowerShell and hashed using `Get-FileHash` with SHA-256. A consolidated inventory was generated from the downloaded files. Its hashes matched those recorded during initial collection.

Hashes provide a means of detecting changes to the downloaded files. They do not independently authenticate the original messages or the publisher's extraction process.

### Cross-Platform Integrity Verification

The SHA-256 hashes were initially calculated in Windows PowerShell using `Get-FileHash`. The same evidence files were subsequently examined in Windows Subsystem for Linux (WSL) using `sha256sum`.

All three SHA-256 values matched across both environments. This confirmed that the examined files had identical contents during the two integrity checks.

## 3. Examination Methodology

The examination followed these procedures:

1. Downloaded three publicly available redacted message extracts.
2. Recorded their filenames, file sizes, source repository, and SHA-256 hashes.
3. Inspected the JSON records to identify timestamps, claimed organizations, message contents, and embedded URLs.
4. Parsed defanged URLs locally using PowerShell's `System.Uri` functionality.
5. Compared hostname and path components to identify potentially misleading domain constructions.
6. Consulted official public sources to assess reported impersonation patterns.
7. Documented observations, interpretations, and examination limitations separately.

No suspicious URL was opened during the examination. URL normalization was performed locally for parsing purposes.

## 4. Examination Findings

### 4.1 Evidence E001 — Courier Delivery Message

**Timestamp:** July 11, 2026, 02:17:22 UTC  
**Claimed organization:** Ninja Van  
**Sender:** +212 [redacted]

The message claimed that a parcel could not be delivered because of incorrect address information and directed the recipient to update the information.

**Defanged URL:** `hxxp://ninjavan[.]kyets[.]top/en-sg`

**Locally verified URL components:**
- Scheme: HTTP
- Hostname: `ninjavan.kyets.top`
- Base domain: `kyets.top`
- Path: `/en-sg`

The company name appears as a subdomain label rather than the base domain. The message also uses cancellation and return-of-parcel language to encourage action.

A Singapore Police Force advisory published July 15, 2026 describes similar courier-impersonation techniques involving delivery-address issues, misleading websites, and `+212` sender numbers.

**Assessment:** Consistent with suspected courier-impersonation smishing. A connection to any particular reported campaign is unconfirmed.

### 4.2 Evidence E002 — Toll Payment Message

**Timestamp:** June 19, 2026, 07:18:50 UTC  
**Claimed organization:** Land Transport Authority  
**Sender:** +212 [redacted]

The message claimed that a $3.50 toll payment had failed and threatened a $70 fine if payment was not completed.

**Defanged URL:** `hxxp://onemoatoring[.]top/lta[.]gov[.]sg`

**Locally verified URL components:**
- Scheme: HTTP
- Hostname: `onemoatoring.top`
- Base domain: `onemoatoring.top`
- Path: `/lta.gov.sg`

The hostname resembles the official OneMotoring service but uses different spelling and a different domain. The string `lta.gov.sg` appears in the URL path, not the hostname.

The official Land Transport Authority website warns against payment links sent through messages.

**Assessment:** Consistent with suspected government-agency impersonation and payment phishing.

### 4.3 Evidence E003 — Customs Clearance Message

**Timestamp:** October 30, 2026, 05:44:37 UTC  
**Claimed organization:** TracX Logis  
**Sender:** +880 [redacted]

The message claimed that a parcel was delayed because of customs clearance problems. It directed the recipient to review shipment information and included a deadline of 6:00 PM Singapore time.

**Defanged URL:** `hxxps://tracxlogis[.]lkzh[.]top/sg[.]com`

**Locally verified URL components:**
- Scheme: HTTPS
- Hostname: `tracxlogis.lkzh.top`
- Base domain: `lkzh.top`
- Path: `/sg.com`

The URL contains a brand-like subdomain and a geographic-looking path. The message also provides an alleged customer-support phone number.

The legitimacy of TracX Logis and the ownership of the supplied support number were not independently established.

**Assessment:** Suspicious delivery-related solicitation with potentially misleading URL construction. Confirmed impersonation cannot be established from the available evidence alone.

## 5. Comparative Findings

| Indicator                         | E001          | E002              | E003                    |
|-----------------------------------|---------------|-------------------|-------------------------|
| Delivery or payment pretext       | Delivery      | Toll payment      | Customs clearance       |
| Claimed organizational authority  | Courier       | Government agency | Logistics company       |
| URL uses a brand-like subdomain   | Yes           | No                | Yes                     |
| Official-looking text in URL path | No            | Yes               | Geographic-looking text |
| Time pressure or consequence      | Parcel return | Financial penalty | Delivery delay          |
| Sender prefix                     | +212          | +212              | +880                    |

All three samples use an organizational claim and request recipient action through an external link.

The URLs demonstrate different potentially misleading constructions, including brand-like subdomains, lookalike hostnames, and official-looking path components.

These similarities do not prove that the messages share a common origin.

## 6. Limitations

- The evidence consists of redacted JSON extracts, not complete device images or original messaging databases.
- The original extraction process could not be independently validated.
- Sender identifiers may be spoofed or otherwise unreliable for attribution.
- The suspicious websites were not visited or examined.
- No DNS history, hosting records, payment records, or recipient-device activity was acquired.
- The available evidence cannot establish whether recipients visited the links or suffered financial loss.
- Three samples from one public collection are insufficient to estimate the prevalence of these techniques.

## 7. Conclusion

The examination identified indicators consistent with suspected mobile-message phishing and organizational impersonation.

Independent URL parsing verified that the suspicious hostnames and paths differed from what the messages appeared to imply. Published government and organizational guidance provided additional context for assessing the messages.

The project demonstrates a limited but reproducible approach to examining publicly available mobile-message extracts, preserving downloaded evidence, identifying suspicious URL structures, and documenting investigative limitations.

## 8. References

1. Public Message Corpus — https://github.com/cw-l/message-corpus
2. Singapore Police Force, *Police Advisory on Phishing Scams Impersonating Courier Companies*, July 15, 2026 — https://www.police.gov.sg/media-hub/news/2026/07/20260715_police_advisory_on_phishing_scams_impersonating_courier_companies
3. Ninja Van Singapore — https://www.ninjavan.co/en-sg/support/recipient-support/parcel-scams-advisory
4. Land Transport Authority, OneMotoring — https://onemotoring.lta.gov.sg/content/onemotoring/home.html