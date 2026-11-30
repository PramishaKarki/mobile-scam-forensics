# Evidence E002 — Toll Payment Impersonation

## Evidence Identification

Evidence ID: E002  
File: sample02.json  
Source: cw-l/message-corpus, GitHub  
Recorded timestamp: June 19, 2026, 07:18:50 UTC  
SHA-256: 502CDEC7819B00B6994BE9026EB251546676789E22C38429DA8594AAA8E40FA6

## Observations

The message claims to originate from Singapore's Land Transport Authority (LTA). It describes an unpaid ERP toll of $3.50 and warns of a $70 fine if the recipient does not complete payment.

The message contains the defanged URL:

"hxxp://onemoatoring[.]top/lta[.]gov[.]sg"

It also instructs the recipient to reply with "y" or copy the link into Safari.

## Preliminary URL Analysis

The URL appears designed to resemble the legitimate OneMotoring service. However, its hostname is "onemoatoring.top", rather than the official "onemotoring.lta.gov.sg".

The string "lta.gov.sg" appears within the URL path and does not establish a connection to the government domain.

## Independent Reference

The official OneMotoring website states that legitimate LTA SMS messages do not contain payment links.

Source: https://onemotoring.lta.gov.sg/content/onemotoring/home.html

## Preliminary Assessment

The message is consistent with a suspected government-agency impersonation and payment phishing attempt.

Indicators include a misleading hostname, a payment demand, a threatened penalty, and instructions directing the recipient toward an external website.

## Limitations

The evidence does not establish the sender's identity, whether the URL was operational, whether the recipient interacted with it, or whether any payment occurred.

No suspicious website was accessed.