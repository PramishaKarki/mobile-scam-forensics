# Mobile Scam Evidence Triage and Preservation

**An Independent Digital Forensics Research Project**

This project examines three publicly available, redacted mobile-message extracts associated with suspected consumer fraud. It focuses on evidence integrity, suspicious URL analysis, organizational impersonation, and accurate documentation of forensic findings.

The project uses a reproducible examination process to distinguish directly observable evidence from investigative interpretation.

## Project Objectives

- Preserve downloaded evidence and verify file integrity using SHA-256 hashing.
- Examine recorded message metadata, including timestamps and sender identifiers.
- Analyze suspicious URL structures without accessing the websites.
- Identify and compare potential phishing and impersonation indicators.
- Document findings, investigative limitations, and evidence-handling procedures.
- Develop an introductory educational guide for mobile scam evidence preservation.

## Evidence Source

The samples were obtained from the public [Message Corpus](https://github.com/cw-l/message-corpus), which publishes redacted scam, spam, and phishing messages for security research and education.

The examined records contain a timestamp, sender identifier, and message body.

**Important:** These files are redacted message extracts, not complete mobile-device images or original Apple Messages databases. The project does not claim to have performed device acquisition or independently authenticated the original messages.

## Tools and Methods

| Tool                       | Purpose                                              |
|----------------------------|------------------------------------------------------|
| Windows PowerShell         | Evidence collection and file inspection              |
| SHA-256 (`Get-FileHash`)   | File-integrity verification                          |
| PowerShell `System.Uri`    | Local parsing of suspicious URL strings              |
| Visual Studio Code         | Examination notes and documentation                  |
| Official public advisories | Contextual verification of suspected scam techniques |

No suspicious websites were accessed during examination.

## Evidence Examined

| Evidence ID | Message Type                          | File Size |
|-------------|---------------------------------------|-----------|
| E001        | Parcel delivery impersonation         | 585 bytes |
| E002        | Government toll-payment impersonation | 762 bytes |
| E003        | Customs clearance solicitation        | 853 bytes |

The complete SHA-256 hashes are recorded in [Evidence Inventory](analysis/evidence-inventory.csv).

## Examination Methodology

1. Acquired three published redacted message extracts.
2. Preserved the downloaded files and calculated SHA-256 hashes.
3. Created an evidence inventory containing identifiers, sizes, timestamps, and hashes.
4. Examined message content for claims, requests, deadlines, and potential fraud indicators.
5. Parsed defanged URLs locally to identify their schemes, hostnames, and paths.
6. Consulted official sources for context about reported impersonation techniques.
7. Compared observations across the three samples.
8. Documented findings and limitations in a consolidated examination report.

## Key Findings

**E001 — Delivery notification**

The message claims to represent Ninja Van and directs the recipient to a URL using `ninjavan` as a subdomain of `kyets.top`. It also applies pressure through a threatened parcel return.

**E002 — Toll-payment notice**

The message claims to represent Singapore's Land Transport Authority. Its hostname, `onemoatoring.top`, resembles the legitimate OneMotoring service, while `lta.gov.sg` appears in the URL path rather than the hostname.

**E003 — Customs clearance notice**

The message claims that a parcel is delayed and directs the recipient to `tracxlogis.lkzh.top`. The legitimacy of the named organization and its claimed support information was not independently established.

Across the three samples, the examination identified potentially misleading URL structures and requests for recipient action under delivery-related or financial pressure.

These similarities do not establish common authorship or a shared criminal campaign.

## Project Documentation

- [Forensic Examination Report](report/investigation-report.md)
- [Evidence Inventory](analysis/evidence-inventory.csv)
- [Comparative Analysis](analysis/comparative-analysis.md)
- [Mobile Evidence Preservation Guide](mobile-evidence-preservation-guide.md)

## Scope and Limitations

This project is a limited forensic examination of redacted public message records.

It does not include:
- Physical mobile-device examination or forensic acquisition.
- Recovery of deleted messages.
- Independent verification of the original device or extraction process.
- Interaction with suspected phishing websites.
- Criminal attribution or assessment of victim financial loss.

File hashes verify consistency of the downloaded files but do not independently prove message authenticity.

## References

- [Public Message Corpus](https://github.com/cw-l/message-corpus)
- [Singapore Police Force](https://www.police.gov.sg/)
- [Land Transport Authority — OneMotoring](https://onemotoring.lta.gov.sg/)
- [Scientific Working Group on Digital Evidence](https://www.swgde.org/)
- [NIST — Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final)

## Disclaimer

This is an independent educational research project using publicly available, redacted evidence. It is not an official criminal investigation, law-enforcement report, or operational evidence-handling procedure.