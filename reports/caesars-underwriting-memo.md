# Cyber Insurance Underwriting Memo: Caesars Entertainment, Inc.

**Insured:** Caesars Entertainment, Inc. (NASDAQ: CZR)  
**Business:** Gaming, hospitality, hotels, entertainment, retail and online gaming  
**Evidence reviewed:** FY2025 Form 10-K; September 2023 Form 8-K; related public incident and litigation disclosures  
**Purpose:** Preliminary public-information underwriting assessment  
**Assessment date:** December 7, 2026

## Executive view

Caesars has a demonstrated privacy and third-party access exposure. In September 2023, the company disclosed that an unauthorized actor accessed its IT network through a social-engineering attack on an outsourced IT support vendor and obtained a copy of its loyalty program database, which included driver’s license numbers and/or Social Security numbers for a significant number of members. Caesars stated that customer-facing operations were not disrupted by that incident. Its FY2025 Form 10-K reports ongoing litigation and state regulator inquiries, as well as pursuit of insurance reimbursements for incident costs.

The 2025 filing describes a cybersecurity team, incident-response plan, SOC, external cybersecurity service providers, employee security training, phishing and email-security training, technical simulations, executive tabletop exercises, third-party risk management and cyber insurance. It also describes escalation to legal counsel, an executive steering committee, the Board and regulators where appropriate.

**Preliminary underwriting posture: material third-party and privacy exposure, with comparatively detailed public description of incident-response structure; validate supplier access governance and identity controls.** The filing does not prove the effectiveness of those controls.

## Governance and control observations

**Positive evidence**
- A dedicated cybersecurity team is responsible for protecting critical systems and information.
- The company describes risk assessments, external cybersecurity service providers, formal employee training and supplemental phishing/email-security training.
- A cybersecurity incident-response plan and Security Operations Center are in place, according to the filing.
- The company conducts technical attack/response simulations and executive tabletop exercises.
- Cybersecurity risks are integrated into enterprise risk management and may be escalated to legal counsel, the Cybersecurity & Privacy Executive Steering Committee, the Board or regulators.
- The company evaluates new third-party providers and maintains communication channels with key providers. It reports cyber insurance for certain incident expenses.

**Underwriting concerns and unknowns**
- The 2023 incident demonstrates that a social-engineering compromise at an outsourced IT support vendor can become an insured’s network and customer-data event.
- The company states that it relies on third parties to communicate incidents in a timely manner. Underwriting should test contractual notification windows, monitoring independence and the ability to detect vendor compromise without waiting for vendor notification.
- Public disclosures do not quantify phishing-resistant MFA, vendor privileged-access restrictions, session recording, data minimization, encryption/key-management, SOC coverage or recovery-test performance.
- The filing says the company is pursuing insurance reimbursements for incident costs. That does not establish the amount recovered, policy scope, exclusions or the adequacy of current coverage.
- Caesars reports that customer-facing operations were not impacted by the 2023 incident in its September 2023 Form 8-K. This is a positive availability outcome for that event, but does not eliminate privacy, litigation or future business-interruption exposure.

## Likely loss scenarios

1. **Compromised supplier account and loyalty-data exfiltration.** An attacker social-engineers a vendor employee or compromises a supplier identity, then uses authorized access to reach sensitive customer records. Caesars’ 2023 disclosure provides a direct precedent. Potential loss components: forensic response, notification, identity protection, legal defense, class actions, regulator inquiries, customer remediation and reputational impact.

2. **Ransomware or destructive intrusion affecting casino and digital operations.** An attacker moves from a remote access or supplier foothold into critical systems, causing service degradation or forced isolation. Potential loss components: incident response, restoration, extra expense, business interruption across properties, and interruption to online wagering or loyalty services. This is a plausible scenario for a geographically distributed gaming operator, not a claim that Caesars experienced this specific event.

3. **Regulatory and litigation costs following a privacy event.** Exposure of government identifiers or loyalty-account information can lead to consumer claims and state regulator inquiries even if payment-card data is not involved and operations remain available. Caesars disclosed class-action litigation and regulator inquiries arising from the 2023 incident. Potential loss components: defense, settlements, regulatory response, notification and mandated security improvements.

## Questions for the CISO

1. What specific changes were made after the 2023 outsourced IT support vendor incident, and what independent testing demonstrates those changes are effective?
2. Which vendors can access the Caesars network or sensitive customer data? Are access paths unique, time-limited, monitored and protected by phishing-resistant MFA?
3. Are vendor sessions brokered, recorded and restricted to approved systems? How quickly can access be revoked across all suppliers during an incident?
4. How does Caesars independently detect suspicious activity in vendor accounts, rather than relying solely on the vendor to report a compromise?
5. What controls limit access to loyalty data, including least privilege, tokenization or masking, bulk-export monitoring, encryption and retention limits?
6. What are current SOC monitoring coverage, escalation SLAs, mean time to contain and critical vulnerability remediation metrics?
7. What recovery objectives apply to casino, hotel, loyalty and online gaming services, and when were backups restored in a test that included identity compromise?

## Three cost-effective recommendations

1. **Harden and continuously review supplier access.** Require phishing-resistant MFA for vendor access, dedicated named accounts, just-in-time access, device posture checks and session logging. Remove shared vendor credentials and automatically expire access after the approved service window. Review privileged supplier access monthly.

2. **Reduce the value and blast radius of loyalty data.** Apply least-privilege access, field-level masking or tokenization where practical, export-volume alerts and documented retention/deletion rules. Separate support workflows from bulk customer-data access. Test whether a compromised vendor identity can retrieve a large loyalty-data export.

3. **Test detection and response across the supplier boundary.** Run a tabletop that begins with a compromised outsourced support provider and includes legal, privacy, operations, procurement and the vendor. Measure time to identify, suspend supplier access, scope data exposure and notify stakeholders. Convert findings into tracked remediation actions with owners and due dates.

## Underwriting information required before binding

Request a complete vendor inventory with criticality and access levels; the 2023 incident root-cause report and independent remediation validation; vendor MFA and privileged-access evidence; supplier contract notification clauses; SOC coverage and incident metrics; data-flow and retention maps for loyalty information; external penetration-test summary; vulnerability remediation ageing; backup restoration and business continuity test results; prior cyber claims and recoveries; and current policy schedules, retentions, sublimits and exclusions.

**Conclusion:** Caesars’ disclosures describe a formal security program with SOC, incident response, exercises, third-party risk processes and Board escalation. The 2023 incident nevertheless demonstrates a concrete supplier-to-enterprise privacy loss pathway. Prioritize validation of supplier identity controls, data access restrictions and independent monitoring. Public information is insufficient to determine pricing, limits or insurability.

---
*Evidence discipline: disclosed facts are distinguished from analytical scenarios. No unsupported loss amounts, probabilities or policy terms are estimated.*
