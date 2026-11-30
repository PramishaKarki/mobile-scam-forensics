# Comparative Analysis — E001, E002, and E003

## Objective

Identify similarities and differences in the suspected phishing and impersonation techniques observed across three publicly available mobile-message extracts.

## Findings

**Evidence E001 — Courier Delivery**

The message claims to represent Ninja Van and uses an incorrect delivery address as its pretext. The URL contains the company name as a subdomain of `kyets.top`.

**Evidence E002 — Toll Payment**

The message claims to represent Singapore's Land Transport Authority and threatens a financial penalty. The hostname `onemoatoring.top` resembles the official OneMotoring service, while `lta.gov.sg` appears in the URL path rather than the hostname.

**Evidence E003 — Customs Clearance**

The message claims that a parcel is delayed because of customs clearance issues. The URL contains the brand-like subdomain `tracxlogis` under `lkzh.top` and the path `/sg.com`. The legitimacy of the named logistics organization was not independently established.

## Comparative Observations

| Indicator | E001 | E002 | E003 |
|---|---|---|---|
| Pretext | Failed delivery | Unpaid toll | Customs clearance |
| Claimed authority | Courier company | Government agency | Logistics company |
| URL technique | Brand-like subdomain | Lookalike hostname | Brand-like subdomain |
| Pressure tactic | Parcel return | Financial penalty | Delivery delay and deadline |
| Sender prefix | +212 | +212 | +880 |

## Interpretation

All three messages direct recipients to external websites using potentially misleading URL structures and consequences intended to encourage action.

E001 and E002 share the `+212` sender prefix, but this does not establish common authorship or a coordinated campaign.

E003 demonstrates a similar delivery-related solicitation, although organizational impersonation has not been independently confirmed.

## Limitations

The analysis is based on redacted message extracts rather than complete mobile-device acquisitions. It cannot establish sender identities, verify website functionality, determine victim interactions, or prove financial losses.

No suspicious websites were accessed during the examination.