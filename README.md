# Governing AI in Tourism: AI Security Policies and a Compliance Plan

A GRC project from my M.S. in Cybersecurity Management. Our team wrote three information security policies and a continuous compliance plan to govern how employees at a global tour operator use AI tools, including generative AI. Everything maps to NIST CSF 2.0, with the NIST AI RMF 1.0 and the McCumber Cube used to shape the action items.

> **About the company name:** the project was built with input from an HR leader at a real travel company. For this public version I replaced the company with **Contoso Travel**, a fictional name, and removed the advisor's name and other identifying details. The policies, risks, and analysis are the same as what we submitted.

## Why this problem

Companies are picking up AI tools much faster than they are writing rules for them. IBM's 2025 Cost of a Data Breach research (Kessem, 2025) found that 63% of the 600 organizations studied had no AI governance policies, and that heavy shadow AI added about $670,000 to the average breach cost. For a tour operator this is a real issue. Staff handle passport numbers and payment details all day, and there is constant pressure to answer customers fast. Pasting a customer email into a public chatbot is an easy shortcut.

NIST CSF 2.0 and the AI RMF tell you what outcomes to aim for. They don't hand you a policy. So we tried to write one that a mid-sized company could actually adopt.

## What's in this repo

| Path | What it is |
| --- | --- |
| [`docs/AI_Governance_Executive_Report.pdf`](docs/AI_Governance_Executive_Report.pdf) | Full executive report (problem, facts, scope, risk management, action plan, costs, appendix with policy drafts) |
| [`docs/AI_Governance_Poster.pdf`](docs/AI_Governance_Poster.pdf) | One-page research poster summarizing the project |
| [`policies/`](policies/) | The three policy drafts in Markdown |
| [`compliance/compliance-plan.md`](compliance/compliance-plan.md) | The compliance plan, measures, and maturity target |
| [`risk-and-controls/risk-register.csv`](risk-and-controls/risk-register.csv) | Top five AI-related cyber risks with likelihood, impact, and action items |
| [`risk-and-controls/control-mapping.csv`](risk-and-controls/control-mapping.csv) | Action items mapped to risks, CSF 2.0 subcategories, and the McCumber Cube |
| [`risk-and-controls/cost-estimate.csv`](risk-and-controls/cost-estimate.csv) | Cost estimate by action item ($16,450 total) |
| `docs/source/` | Editable Word and PowerPoint versions |

## The policies

| Policy | Main safeguards | Owner |
| --- | --- | --- |
| [AI Acceptable Use](policies/01-ai-acceptable-use-policy.md) | Approved tool list, no customer PII or payment data in unapproved tools, company-managed AI accounts with MFA, human review of AI content sent to customers | Cybersecurity Lead |
| [AI Data Privacy and Protection](policies/02-ai-data-privacy-protection-policy.md) | Four data classes, restricted data never goes into public AI, data minimization, no vendor retention or training without approval, legal review for EU travelers (GDPR, EU AI Act) | Cybersecurity Lead with legal counsel |
| [Third-Party AI Vendor Governance](policies/03-third-party-ai-vendor-governance-policy.md) | Vendor review before purchase, contract terms for data ownership, retention and breach notice, least access, yearly review | Cybersecurity Lead with Procurement |

Each policy has a named owner, a review cycle, and a way to measure compliance. That was on purpose. Batool et al. (2025) reviewed 61 papers on AI governance and only five fully covered who is accountable, what is governed, when, and how. We wanted every policy to answer all four.

## Risk register

| # | Threat | Likelihood | Impact | Action |
| --- | --- | --- | --- | --- |
| 1 | Unapproved GenAI use (shadow AI) | High | High | ACT1, ACT3 |
| 2 | Vulnerable third-party AI services | Medium | High | ACT2 |
| 3 | AI-enabled phishing and social engineering | High | Medium | ACT3 |
| 4 | Account takeover of AI tool accounts | Medium | Medium | ACT1 |
| 5 | Prompt injection | Medium | Medium | ACT2, ACT3 |

## How compliance works

```mermaid
flowchart LR
    A[Training] --> B[Monitoring] --> C[Quarterly Audit] --> D[Reporting] --> E[Policy Review]
    E -. findings update the risk register .-> A
```

HR runs training. The Cybersecurity Lead handles monitoring and the quarterly audits, and reports to leadership. Audit findings go back into the risk register, so the cycle starts over. The goal is to move the company from CSF 2.0 Tier 1 (Partial) to Tier 2 (Risk Informed) for the Govern and Protect functions.

## My part

This was a two-person team project. <!-- Add your teammate's name or GitHub here if she is OK with it. --> I owned the Project Scope and Goals, Risk Management, Recommended Solution, and Proposed Costs sections, and we worked on the policies and compliance plan together.

## Limitations and what I'd look at next

- This is a proposal. Nothing was rolled out, so there is no real audit data behind it.
- The Tier 1 starting point is an estimate. A real gap assessment would be needed to confirm it.
- The costs are estimates. Legal review, software, and training numbers would need actual vendor quotes.
- The plan mostly covers Govern, Protect, and Detect. Respond and Recover aren't really addressed. An AI-specific incident response playbook (for example, what to do when someone leaks customer data into a chatbot) would be the obvious next piece.
- I mapped action items to CSF subcategories, but not each individual safeguard (AUP-01, PRV-03, and so on). A safeguard-level crosswalk to CSF 2.0 and the AI RMF would make this more useful as an audit tool. I'm still working out how the AI RMF subcategories line up with CSF in some places.

## AI assistance

We listed Gemini (Google) and Claude (Anthropic) as virtual team members in the submitted work. Seemed right to say the same here, especially for a project about AI governance.

## References

- Batool, A., Zowghi, D., & Bano, M. (2025). AI governance: A systematic literature review. *AI and Ethics, 5*(3), 3265–3279. https://doi.org/10.1007/s43681-024-00653-w
- European Parliament & Council of the European Union. (2016). General Data Protection Regulation, Regulation (EU) 2016/679. https://eur-lex.europa.eu/eli/reg/2016/679/oj
- European Parliament & Council of the European Union. (2024). Artificial Intelligence Act, Regulation (EU) 2024/1689. https://eur-lex.europa.eu/eli/reg/2024/1689/oj
- Kessem, L. (2025). *2025 cost of a data breach report: Navigating the AI rush without sidelining security*. IBM. https://www.ibm.com/think/x-force/2025-cost-of-a-data-breach-navigating-ai
- McCumber, J. (2004). *Assessing and managing security risk in IT systems: A structured methodology*. Auerbach Publications.
- NIST. (2023). *AI Risk Management Framework (AI RMF 1.0)*, NIST AI 100-1. https://doi.org/10.6028/NIST.AI.100-1
- NIST. (2024a). *Generative AI Profile*, NIST AI 600-1. https://doi.org/10.6028/NIST.AI.600-1
- NIST. (2024b). *The NIST Cybersecurity Framework (CSF) 2.0*, NIST CSWP 29. https://doi.org/10.6028/NIST.CSWP.29
- OWASP GenAI Security Project. (2025). *LLM01:2025 Prompt injection*. https://genai.owasp.org/llmrisk/llm01-prompt-injection/
- SANS Institute. Information security policy templates (Artificial Intelligence Standard; Third-Party Management Policy). https://www.sans.org/information-security-policy
