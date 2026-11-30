## Evidence E001 — Preliminary Forensic Analysis

## Evidence Information

- Evidence ID: E001
- File: sample01.json
- Type: Redacted iMessage JSON extract
- Recorded timestamp: July 11, 2026, 02:17:22 UTC
- Claimed organization: Ninja Van
- Classification: Suspected delivery-impersonation smishing

## Observations

The message claims a parcel cannot be delivered because of incorrect address information. It instructs the recipient to visit a website and threatens cancellation or return of the parcel if no action is taken.

The embedded URL is "hxxp://ninjavan[.]kyets[.]top/en-sg".

The URL contains the company's name but uses "kyets.top" as the registered-domain portion rather than Ninja Van's official "ninjavan.co" domain.

## Open-Source Intelligence Findings

A Singapore Police Force advisory dated July 15, 2026, documents courier-impersonation phishing messages involving invalid delivery addresses, misleading links, and sender numbers using the +212 country code.

The examined message is consistent with these documented characteristics.

Sources:
- Singapore Police Force — Police Advisory on Phishing Scams Impersonating Courier Companies (July 15, 2026)
- Ninja Van Singapore — Parcel Delivery Scams Advisory

## Preliminary Assessment

Evidence E001 is consistent with a suspected delivery-impersonation smishing attempt.

This assessment is supported by the misleading URL structure, the request for recipient action, urgency language, and similarities to documented phishing activity.

However, the available evidence does not establish the actual sender, whether the website collected information, whether the recipient interacted with the message, or whether financial loss occurred.

The relationship between this individual sample and the cases referenced in the police advisory is unconfirmed.

## Examination Limitations

The source is a redacted JSON extract rather than a complete mobile-device acquisition. No direct examination of the original Apple Messages database or device was performed. No suspicious website was accessed.

## Preliminary Conclusion

The evidence supports classifying the message as suspicious and consistent with a known courier-impersonation phishing pattern. Further attribution or victim-impact conclusions would require additional evidence.

## URL Structure Examination

The embedded URL was examined using PowerShell's "System.Uri" parser. The defanged URL was normalized in memory for parsing only; no connection to the website was made.

Results:
- Scheme: "http"
- Hostname: "ninjavan.kyets.top"
- Base domain: "kyets.top"
- Subdomain: "ninjavan"
- Path: "/en-sg"

The hostname contains the name of the organization being impersonated, but the base domain differs from the organization's official domain.

This finding supports the assessment that the message may be attempting delivery-company impersonation. The examination does not establish domain ownership or whether the website was operational when the message was received.