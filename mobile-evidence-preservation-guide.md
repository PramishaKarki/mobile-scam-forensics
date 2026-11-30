# Preserving Mobile Evidence in Suspected Scam Investigations

**Educational Quick Reference | Mobile Scam Forensics Project**

**Purpose:** Provide an introductory reference for preserving potentially relevant mobile messages and associated digital evidence during suspected phishing, smishing, and consumer-fraud investigations.

### 1. Document the Initial Evidence

- Record the date, time, location, and circumstances in which the evidence was identified.
- Identify the device manufacturer, model, and visible condition when available.
- Document whether the device is powered on or off, locked or unlocked, and connected to a network.
- Photograph relevant visible evidence without unnecessarily interacting with the device.

### 2. Preserve the Mobile Device

- Avoid unnecessary interaction with the device, including opening messages, clicking links, or modifying settings.
- If the device is powered off, leave it off pending qualified forensic examination.
- If the device is powered on, preserving its current power and lock state may be important.
- Network isolation may be necessary to reduce remote modification or deletion risks, but the method should be selected by trained personnel.
- Follow organizational procedures and consult a qualified examiner before taking actions that could alter the evidence.

### 3. Preserve Scam-Related Records

Potentially relevant evidence includes:

- Original messages and associated timestamps
- Sender identifiers and message metadata
- Embedded URLs and attachments
- Browser history and application activity
- Related payment records or communications

Where authorized and technically feasible, preserve original records or forensic extractions rather than relying solely on screenshots. Screenshots may provide useful context but can omit important metadata.

Do not visit suspicious links or contact alleged senders during initial evidence preservation.

### 4. Maintain Evidence Integrity

- Assign a unique identifier to each evidence item.
- Record its origin, collection method, date, and responsible person.
- Preserve original data and perform analysis on appropriate working copies.
- Calculate and record cryptographic hashes, such as SHA-256, for acquired digital files when appropriate.
- Document evidence transfers, examiner actions, tools used, and any changes made during collection.

A matching hash supports file-integrity verification but does not independently prove that the original information is authentic.

### 5. Report Findings Carefully

Distinguish between:

**Observation:** What the available evidence directly contains.

**Interpretation:** What the evidence may indicate.

**Unverified information:** What requires additional investigation.

A suspicious URL, sender number, or message alone does not establish criminal attribution or prove that a victim suffered financial loss.

### References

1. Scientific Working Group on Digital Evidence (SWGDE). *Best Practices for Mobile Device Evidence Collection, Preservation, Handling, and Acquisition*, 18-F-003-2.0.  
   https://www.swgde.org/documents/published-complete-listing/18-f-003-2/

2. National Institute of Standards and Technology (NIST). *Guidelines on Mobile Device Forensics*, SP 800-101 Revision 1.  
   https://csrc.nist.gov/pubs/sp/800/101/r1/final

---

*Note: This document is a student-developed educational reference. It is not an official law enforcement standard operating procedure and does not replace agency policies, legal requirements, or qualified forensic training.*