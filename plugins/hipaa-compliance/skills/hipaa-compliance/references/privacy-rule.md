# HIPAA Privacy Rule Reference
## 45 CFR Part 164, Subparts A and E

> **Last verified:** 2026-12-05. Reflects the November 2026 Privacy Rule final rule (91 FR 74848, Nov. 19, 2026; effective Jan. 19, 2027; compliance July 19, 2027).

---

## Table of Contents
1. [Applicability & Scope](#1-applicability--scope)
2. [Uses and Disclosures - General Rules](#2-uses-and-disclosures--general-rules)
3. [Permitted Uses Without Authorization](#3-permitted-uses-without-authorization)
4. [Patient Rights](#4-patient-rights)
5. [Notice of Privacy Practices (NPP)](#5-notice-of-privacy-practices-npp)
6. [Minimum Necessary Standard](#6-minimum-necessary-standard)
7. [Authorization Requirements](#7-authorization-requirements)
8. [Special Categories of PHI](#8-special-categories-of-phi)
9. [Administrative Requirements](#9-administrative-requirements)
10. [Marketing & Fundraising](#10-marketing--fundraising)

---

## 1. Applicability & Scope

**Covered Entities (CEs)** subject to Privacy Rule:
- Health plans (insurance companies, HMOs, employer-sponsored plans with 50+ participants)
- Healthcare clearinghouses
- Healthcare providers who transmit health information electronically

**Business Associates (BAs):**
- Entities that create, receive, maintain, or transmit PHI on behalf of a CE
- Must sign a **Business Associate Agreement (BAA)** before PHI is shared
- Subject to Security Rule; portions of Privacy Rule apply via BAA

**PHI Definition** (§160.103; §164.501 holds Privacy-Rule-specific definitions):
Protected Health Information = health information that:
- Is created or received by a CE/BA
- Relates to past/present/future physical or mental health condition, healthcare provision, or payment
- Identifies or could reasonably identify the individual

**Does NOT apply to:**
- Employers acting in their employer capacity
- Life insurers (unless also a health plan)
- Workers' comp carriers (in most states, not subject to HIPAA directly)
- Education records (FERPA applies instead)

---

## 2. Uses and Disclosures - General Rules

### General Prohibition (§164.502(a))
A CE/BA may not use or disclose PHI except as permitted or required by the Privacy Rule.

### Required Disclosures (§164.502(a)(2))
- To the **individual** (upon request for access or accounting)
- To the **individual's designee** under the new right to direct electronic EHR copies (§164.502(a)(2)(ii), added by the November 2026 final rule)
- To **HHS** for compliance investigations/enforcement

### Consent vs. Authorization vs. Agreement
| Mechanism | When Required | Notes |
|-----------|--------------|-------|
| Written Authorization | Uses/disclosures beyond TPO, marketing, sale of PHI | Must meet §164.508 requirements |
| Opportunity to agree/object | Facility directories, to family/friends involved in care | Informal; oral ok |
| No permission needed | TPO, public health, law enforcement (limited), etc. | See §164.512 |

---

## 3. Permitted Uses Without Authorization

### Treatment, Payment, Operations (TPO) (§164.506)
- **Treatment**: Providing, coordinating, managing healthcare
- **Payment**: Billing, claims processing, utilization review
- **Operations**: Quality assessment, training, auditing, legal, business planning; the November 2026 final rule adds **individual-level care coordination** to the "health care operations" definition

### Care Coordination (new §164.506(c)(6), effective Jan. 19, 2027)
The November 2026 final rule (91 FR 74848) adds an express permission to disclose PHI to **social services agencies, community-based organizations, and HCBS providers** for individual-level care coordination and case management. Note: the proposed minimum-necessary exception for these disclosures was **NOT finalized**, so the minimum necessary standard still applies.

### Other Permitted Disclosures (§164.512)
| Purpose | Requirements |
|---------|-------------|
| Public health (§164.512(b)) | To authorized public health authorities |
| Abuse/neglect reporting (§164.512(c)) | To government authorities authorized to receive |
| Health oversight (§164.512(d)) | Audits, inspections, licensure by oversight agencies |
| Judicial/administrative (§164.512(e)) | Court order or subpoena with satisfactory assurance |
| Law enforcement (§164.512(f)) | Limited; specific conditions apply (e.g., court order, crime on premises) |
| Research (§164.512(i)) | With IRB/Privacy Board waiver or individual authorization |
| Serious threat (§164.512(j)) | To prevent imminent serious harm to individual or others |
| Workers' comp (§164.512(l)) | As authorized by workers' comp laws |
| Decedents (§164.512(g)) | To coroners, medical examiners, funeral directors |
| Limited data set (§164.514(e)) | Remove direct identifiers; require Data Use Agreement (DUA) |

### Incidental Disclosures (§164.502(a)(1)(iii))
Permitted if:
- Reasonable safeguards are in place
- Minimum necessary standard is met
- Example: A patient overhearing another patient's conversation in a waiting room

---

## 4. Patient Rights

### Right of Access (§164.524)

> **Current law**: The November 2026 Privacy Rule final rule (91 FR 74848, Nov. 19, 2026) rewrote the access provisions. Effective date: **January 19, 2027**; compliance date: **July 19, 2027**. Existing BAAs get a transition under revised §164.532(e): deemed compliant until the earlier of renewal/modification on or after July 19, 2027 or **January 18, 2028** at the latest. The pre-2026 rules below are noted only where needed for context.

- Individuals have the right to inspect and obtain a copy of their PHI in a **designated record set**
- **Timeline (§164.524(b)(2))**: "As soon as practicable, but no later than **15 calendar days**"; **one** extension of up to 30 days is permitted, with a written statement provided within the initial 15 days. This replaces the prior 30-day + 30-day-extension structure. Where another law sets a shorter period, that shorter period is deemed practicable. The same timing structure applies to the new right to direct copies to a third party (§164.524(d)(5)(ii))
- **Format**: Must provide in format requested if readily producible; electronic if requested. A CE must transmit ePHI to or through a **personal health application** (defined at §164.501: individual-managed, not maintained for a CE or another person) if readily producible (§164.524(c)(3)). "Electronic health record" is also now defined at §164.501
- **Fees (§164.524(c)(4))**: Access is **free** when the individual inspects their own PHI or accesses ePHI via an internet-based method: portal view/download/transmit, or a personal health app via a certified API (§164.524(c)(4)(ii)). Otherwise a reasonable, cost-based fee limited to copying labor, supplies, postage, and agreed-upon summaries; no retrieval fees. The final rule **supersedes the 2016 access-fee guidance, including the $6.50 flat-fee method**
- **Posted fee schedule (new §164.525)**: CEs must post a fee schedule on their website and make it available at the point of service
- **Right to direct to a third party (new §164.524(d))**: codifies *Ciox Health v. Azar* (D.D.C. 2020), which vacated the extension of the patient fee cap to third-party directives. The right to direct is limited to **electronic copies of PHI in an EHR**. The proposed fee cap for third-party directives (proposed §164.524(d)(6)) was **NOT adopted**
- **Denials**: Permitted for psychotherapy notes, information compiled for legal proceedings, PHI that could endanger life/safety; some denials are reviewable. A new anti-burden verification rule (§164.514(h)(2)(v)) bars unreasonable verification measures

> **NOT finalized (do not present as law)**: The final rule did not adopt several 2021 NPRM (86 FR 6446) proposals: the right-to-inspect modifications (including personal-device capture), the urgent-request prioritization policy, oral third-party-directive requests, the Requestor-Recipient submission duty, individualized fee estimates and itemized statements, the third-party-directive fee cap, the minimum-necessary exception for care coordination, the "good faith belief" standard replacing professional judgment, the §164.512(j) "reasonably foreseeable" threat standard, and the onsite contact person requirement.

### Right to Amend (§164.526)
- Individual may request amendment to their PHI in a designated record set
- **Timeline**: 60 days to act (one 60-day extension)
- May deny if: CE did not create the record; record is accurate and complete; not part of designated record set

### Right to Accounting of Disclosures (§164.528)
- Right to list of disclosures made in prior 6 years
- **Excludes**: TPO disclosures, to the individual, authorized disclosures, incidental, national security
- **Timeline**: 60 days (one 60-day extension)

### Right to Request Restrictions (§164.522(a))
- Individual may request restrictions on uses/disclosures for TPO or to family/friends
- CE is **not required** to agree - **except**: must honor restriction on disclosure to health plan for service paid out-of-pocket in full

### Right to Confidential Communications (§164.522(b))
- Individual may request alternative means or locations for communications
- CE must accommodate **reasonable requests**; no explanation required from individual
- Health plans must accommodate if individual states disclosure could endanger them

### Right to Notice (§164.520)
- Right to receive a Notice of Privacy Practices (see Section 5)

### Right to Opt Out of Fundraising (§164.514(f))
- Must include opt-out mechanism in every fundraising communication

---

## 5. Notice of Privacy Practices (NPP)

### Required for: All Covered Entities (not BAs)

> **November 2026 final rule changes (91 FR 74848, compliance by July 19, 2027; no NPP-specific transition extension)**:
> - The **written-acknowledgment requirement for direct treatment providers is REMOVED** (no more signed NPP acknowledgment or documentation of good-faith efforts)
> - New required content: the individual's **right to discuss the notice with a designated contact person** (name or title, phone number, and email address); the access rights, including the right to direct electronic copies from an EHR to a third party; and **fee information in the header**
> - The header must say "**Health**" information, not "Medical" information
> - The **inmate exception is removed**
> - Update NPPs by **July 19, 2027**

### Must Be Provided (§164.520(c)):
- At first service delivery (in-person)
- On request
- On CE's website (if one exists)
- Health plans: at enrollment; a reminder of the notice's availability and how to obtain it at least once every 3 years (regardless of whether the notice changed); and, after a material revision, redistribution or posting duties within 60 days (§164.520(c)(1))

### Required NPP Contents (§164.520(b)):
1. **Header**: "THIS NOTICE DESCRIBES HOW HEALTH INFORMATION ABOUT YOU MAY BE USED AND DISCLOSED AND HOW YOU CAN GET ACCESS TO THIS INFORMATION. PLEASE REVIEW IT CAREFULLY." ("Health" replaces "Medical" under the November 2026 final rule; the header must also include fee information)
2. Description of how CE may use/disclose PHI (with examples of TPO + other)
3. Description of other uses requiring authorization
4. Individual rights (access, including the right to direct electronic EHR copies to a third party; amendment, accounting, restrictions, confidential comms, opt-out of fundraising)
5. CE's duties (maintain privacy, notify of breaches, abide by NPP)
6. How to complain (to CE and to HHS; no retaliation)
7. Right to discuss the notice with a designated contact person, with that person's name or title, phone number, and email address
8. Effective date

### Electronic NPP:
- Can be provided electronically if individual agrees
- Must be in plain language

---

## 6. Minimum Necessary Standard

### Rule (§164.502(b), §164.514(d)):
When using or disclosing PHI, or requesting from another CE, make reasonable efforts to limit PHI to the **minimum necessary** to accomplish the intended purpose.

### Applies To:
- Routine disclosures → Establish policies identifying persons who need access + type of PHI
- Non-routine disclosures → Review on case-by-case basis
- Requests from others → Limit requests to minimum necessary

### Does NOT Apply To:
- Disclosures to or requests by a treating provider
- Disclosures to the individual
- Pursuant to individual's authorization
- Required by law
- For HHS compliance activities

### Practical Implementation:
- Role-based access controls in EHR systems
- Need-to-know training for workforce
- De-identify data where full PHI isn't required

---

## 7. Authorization Requirements

### When Required (§164.508):
- Most uses/disclosures not covered by TPO or §164.512 permitted disclosures
- **Always required for**: psychotherapy notes (with limited exceptions), marketing involving financial remuneration, sale of PHI

### Valid Authorization Must Contain (§164.508(c)):
1. Description of PHI to be used/disclosed (specific, meaningful)
2. Name/class of person(s) authorized to make the disclosure
3. Name/class of person(s) to whom disclosure may be made
4. Description of each purpose of the use/disclosure
5. Expiration date or event
6. Individual's signature and date
7. If signed by personal representative: description of authority
8. Statement that individual may revoke
9. Statement about re-disclosure risk (if applicable)
10. Conditioning statement (if authorization is conditioned on treatment/payment)

### Defective Authorization (§164.508(b)(2)):
Authorization is defective if:
- Expiration date has passed
- Not filled out completely
- CE knows it has been revoked
- Compound authorization (combining with another document) when not permitted

---

## 8. Special Categories of PHI

These categories receive **heightened protection** (often under state law as well):

| Category | Notes |
|----------|-------|
| **Psychotherapy notes** | Stored separately; require specific authorization for almost all uses/disclosures |
| **HIV/AIDS information** | Most states have additional restrictions beyond HIPAA |
| **Substance use disorder** (42 CFR Part 2) | Separate federal law with stricter rules than HIPAA |
| **Mental health records** | State law often adds restrictions |
| **Reproductive health** | Most of the April 2024 reproductive health Privacy Rule was **vacated in June 2025** (*Purl v. HHS*, N.D. Tex.). The 42 CFR Part 2 NPP provisions were NOT vacated and their **February 16, 2026 compliance date stands**; within §164.520, only §164.520(b)(1)(ii)(F)-(H) was vacated. The November 2026 final rule does **not** reinstate the vacated provisions. Do not present the vacated disclosure restrictions as current law; check state law |
| **Genetic information** (GINA) | Cannot be used for underwriting by health plans |
| **Minors** | Generally parents are personal representatives; exceptions for emancipated minors, sensitive services |

> **Important**: State laws can be MORE protective than HIPAA. HIPAA sets a floor. Always check state law.

---

## 9. Administrative Requirements

### Policies & Procedures (§164.530(i)):
- Must implement written policies and procedures complying with Privacy Rule
- Must document policies; retain for 6 years from creation or last effective date

### Workforce Training (§164.530(b)):
- Train all workforce members on privacy policies as necessary for them to carry out their functions
- Train new members within reasonable time after joining
- Document training

### Sanctions (§164.530(e)):
- Apply appropriate sanctions against workforce members who violate privacy policies
- Document sanctions

### Complaint Process (§164.530(d)):
- Provide process for individuals to make complaints
- Document all complaints and their disposition

### Privacy Official (§164.530(a)):
- Designate a Privacy Official responsible for developing and implementing policies
- Designate a contact person for receiving complaints

### Retaliation Prohibition (§164.530(g)):
- May not retaliate against individuals for exercising HIPAA rights
- May not retaliate against workforce members for filing complaints or participating in investigations

### Waiver Prohibition (§164.530(h)):
- May not require individuals to waive HIPAA rights as condition of treatment/payment/enrollment

---

## 10. Marketing & Fundraising

### Marketing Definition (§164.501):
Communication about a product/service that encourages recipients to purchase or use the product/service.

### Marketing Requires Authorization EXCEPT:
- Face-to-face communication with individual
- Promotional gifts of nominal value
- Refill reminders (if financial remuneration is reasonably related to CE's cost)
- Communications about health-related products/services offered by CE (own services, treatment alternatives, case management) - if no financial remuneration from third party

### Sale of PHI (§164.502(a)(5)(ii)):
- Generally prohibited without authorization
- Exceptions: public health, research, treatment, sale/merger of business, BAA, providing individual access

### Fundraising (§164.514(f)):
- May use demographic info + dates of service without authorization
- Must include opt-out mechanism in each communication
- Cannot condition treatment on making a donation
