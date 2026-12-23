# Compliance Plan

The compliance plan is how the three policies actually get enforced. Audit findings feed back into the [risk register](../risk-and-controls/risk-register.csv), so the plan runs as a loop and repeats as AI use changes. Findings of non-compliance go to HR for action under the sanctions section of each policy, and the Cybersecurity Lead reports results to senior leadership each quarter.

```mermaid
flowchart LR
    A["1. Training<br/>HR<br/>At hire, then yearly<br/>CSF: PR"] --> B["2. Monitoring<br/>Cybersecurity Lead<br/>Monthly<br/>CSF: DE"]
    B --> C["3. Quarterly Audit<br/>Cybersecurity Lead + dept heads<br/>CSF: GV, DE"]
    C --> D["4. Reporting<br/>To senior leadership<br/>Quarterly<br/>CSF: GV"]
    D --> E["5. Policy Review<br/>Cybersecurity Lead + HR<br/>Yearly<br/>CSF: GV, ID"]
    E -. "findings update the risk register" .-> A
```

## Plan elements

| Element | Description | Owner | Frequency | NIST CSF 2.0 |
| --- | --- | --- | --- | --- |
| Training | HR-led AI cybersecurity training that covers acceptable use, data handling, and AI-enabled phishing | HR | At hire, then yearly | PR (PR.AT-01) |
| Monitoring | Review of the AI tool usage reports that existing tools provide, and of employee reports, for use of unapproved AI tools | Cybersecurity Lead | Monthly | DE (DE.CM-09) |
| Quarterly audit | Check of policy compliance with a sample of AI use, with findings logged and fed into the risk table | Cybersecurity Lead with department heads | Quarterly | GV, DE |
| Policy review | Review of the three policies and the risk table, including new laws and new AI tools | Cybersecurity Lead and HR | Yearly | GV, ID (ID.IM-01) |
| Reporting | Summary of audit results and risk changes for senior leadership | Cybersecurity Lead | Quarterly | GV (GV.OV-01) |

## Compliance measures for each policy

| Policy | Measure | Evidence | Frequency |
| --- | --- | --- | --- |
| AI Acceptable Use Policy | Share of employees who completed training, unapproved AI use found in audits, and reports from employees | Training records, audit notes | Quarterly |
| AI Data Privacy and Protection Policy | Restricted data found in AI tools, and legal review of AI use that involves EU travelers | Audit sample, incident reports | Quarterly |
| Third-Party AI Vendor Governance Policy | AI vendors reviewed before purchase and each year | Vendor list, review records | Before purchase, yearly |

## Maturity target

The current NIST CSF 2.0 Tier for the Govern (GV) and Protect (PR) functions was estimated as **Tier 1 (Partial)**, meaning ad hoc risk management. The target after implementation is **Tier 2 (Risk Informed)**, meaning practices approved by management.
