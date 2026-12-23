# Policy 2: AI Data Privacy and Protection Policy

*Last updated November 2026. Draft written for Contoso Travel, a fictional global tour operator.*

| Field | Value |
| --- | --- |
| Owner | Cybersecurity Lead, with legal counsel for data protection law |
| Review cycle | At least once a year and when a data protection law changes |
| Compliance measure | Quarterly audit sample of data entered into approved AI tools |
| Related action item | ACT2 |
| NIST CSF 2.0 | PR.DS-01 (data at rest), PR.DS-02 (data in transit) |

## Purpose

This policy reduces the risk that data handled by AI tools are exposed, misused, or kept longer than needed, and it supports compliance with the GDPR (Regulation (EU) 2016/679) and the EU AI Act (Regulation (EU) 2024/1689).

## Scope

This policy applies to all data that Contoso Travel employees, contractors, or vendors enter into, or receive from, an AI tool. Exceptions require written approval in advance from the Cybersecurity Lead and legal counsel.

## Definitions

| Term | Meaning |
| --- | --- |
| Restricted data | Data whose exposure could cause serious harm to customers or to the company, such as passport numbers and payment details. |
| Data minimization | Use of only the data that a task needs. |

## Safeguards

| ID | Safeguard |
| --- | --- |
| PRV-01 | Classify data used with AI tools as public, internal, confidential, or restricted. |
| PRV-02 | Prohibit the entry of restricted data, such as passport numbers and payment details, into a public AI tool. |
| PRV-03 | Limit the data entered into an AI tool to the least amount that a task needs, and remove or mask personal details when the task allows it. |
| PRV-04 | Allow an AI tool to keep Contoso Travel data or train on it only when the vendor contract allows it and the data owner has approved it. |
| PRV-05 | Require legal counsel to review AI use that involves data of travelers in the EU against the GDPR and the EU AI Act. |
| PRV-06 | Require employees to report a suspected exposure of personal data through an AI tool to the Cybersecurity Lead without delay, so that legal notice duties can be assessed. |
| PRV-07 | Measure compliance through a quarterly audit sample, incident reports, and the legal review record. |

## Policy sanctions

Non-compliance with this policy may result in disciplinary action in line with Contoso Travel HR policy, up to and including termination of employment. Sanctions are applied consistently and impartially.

## Related documents

- [AI Acceptable Use Policy](01-ai-acceptable-use-policy.md)
- [Third-Party AI Vendor Governance Policy](03-third-party-ai-vendor-governance-policy.md)
- [Compliance Plan](../compliance/compliance-plan.md)
