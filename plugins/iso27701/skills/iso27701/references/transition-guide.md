# ISO 27701:2019 → 2025 Transition Guide

Organizations certified under ISO 27701:2019 have until **October 31, 2028** to transition
to the 2025 edition; 2019 certificates remain valid through 31 October 2028. This guide
covers the key changes, gap analysis approach, and the steps to a successful transition audit.

---

## Transition Milestones (Current as of December 2026)

The transition framework rests on an IAF ICTDS working group consensus - there is **no
numbered IAF resolution** (IAF functions moved to GlobAC in January 2026). Key dates per
the UKAS Technical Bulletin (Revision 1, dated August 18, 2026):

| Milestone | Deadline |
|-----------|----------|
| Certification body gap analyses (UKAS form F659) | No later than December 2026 |
| Accreditation bodies transition all accredited CBs | October 31, 2027 |
| CBs transition all certified clients | October 31, 2028 (2019 certificates valid through 31 October 2028) |

Certification bodies are assessed against **ISO/IEC 27706:2025** (published 14 October 2025,
same day as 27701:2025), which replaces TS 27006-2 as the CB requirements standard.

---

## Why the Standard Changed

ISO 27701:2019 was designed as an *extension* to ISO 27001:2013 and ISO 27002:2013.
When ISO 27001 and ISO 27002 were revised in 2022, ISO 27701 needed realignment.
Rather than publishing another extension, ISO decided to rebuild ISO 27701 as a
standalone Privacy Information Management System (PIMS) standard - removing the
mandatory ISO 27001 prerequisite and making privacy management accessible to
organizations that may not need or want a full ISMS.

---

## Structural Comparison

| Element | 2019 Edition | 2025 Edition |
|---------|-------------|-------------|
| Standard type | Extension of ISO 27001:2013 | Standalone PIMS standard |
| ISO 27001 prerequisite | Mandatory | Optional |
| HLS framework | Derived from ISO 27001 | Own Clauses 4–10 |
| Shared security guidance | Clause 6 - 90+ sub-clauses from ISO 27001/27002 | **Table A.3 - 29 rationalized controls** |
| Controller controls | Annex A (Clause 7) - 31 controls (7.2.1–7.5.4) | **Table A.1 - 31 controls** |
| Processor controls | Annex B (Clause 8) - 18 controls (8.2.1–8.5.8) | **Table A.2 - 18 controls** |
| Annex A purpose | Controller-specific controls | ALL 78 controls in three tables (A.1 controller 31, A.2 processor 18, A.3 shared infosec 29) |
| Annex B purpose | Processor-specific controls | Implementation guidance mirroring Annex A numbering (B.1.2.2 guides A.1.2.2) |
| Implementation guidance | Minimal inline | **Dedicated Annex B** |
| Mapping annexes | GDPR mapping in Annex D | Annex C (ISO/IEC 29100), Annex D (GDPR), Annex E (ISO/IEC 27018/29151), Annex F (2019 correspondence, Table F.1) |
| Control ID format | Clause-based (7.x.x, 8.x.x) | Table-based (A.1.x.x, A.2.x.x, A.3.x) |
| New controls | - | None: the 31 controller and 18 processor controls carry over 1:1 under new A.1/A.2 numbering |

---

## Control Mapping: 2019 → 2025

> **Note on 2019 control IDs:** ISO 27701:2019 used clause-based numbering (7.x.x for
> controllers, 8.x.x for processors). The IDs in the tables below reflect that scheme.
> For the authoritative, exhaustive control-by-control correspondence, consult
> **Annex F of ISO 27701:2025, Table F.1** directly - it is the official correspondence
> table between every 2019 and 2025 control.

### The Renumbering Pattern

The 2019-to-2025 renumbering follows a mechanical pattern, because each 2025 section
uses .1 for the domain objective (controls start at .2):

- **Controller:** 2019 control 7.x.y becomes **A.1.x.(y+1)**
- **Processor:** 2019 control 8.x.y becomes **A.2.x.(y+1)**

Verified anchor mappings (2019 ID, exact 2019 title, 2025 ID):

| 2019 ID | Exact 2019 Title | 2025 ID |
|---------|------------------|---------|
| 7.3.1 | Determining and fulfilling obligations to PII principals | A.1.3.2 |
| 7.3.2 | Determining information for PII principals | A.1.3.3 |
| 7.4.5 | PII de-identification and deletion at the end of processing | A.1.4.6 |
| 7.4.9 | PII transmission controls | A.1.4.10 |
| 7.5.3 | Records of transfer of PII | A.1.5.4 |
| 7.5.4 | Records of PII disclosure to third parties | A.1.5.5 |
| 8.4.3 | PII transmission controls | A.2.4.4 |
| 8.5.7 | Engagement of a subcontractor to process PII | A.2.5.8 |
| 8.5.8 | Change of subcontractor to process PII | A.2.5.9 |

### Controls That Never Existed (do not confirm these)

Treat any reference to the following as an error and correct it - do not validate
made-up control IDs:

- 2019 clause **7.5 ends at 7.5.4** - "A.7.5.5" never existed in the 2019 edition
- 2019 clause **7.4 ends at 7.4.9** - there is no 7.4.10 or higher
- 2019 clause **8.4 ends at 8.4.3** - there is no 8.4.4 or higher
- 2019 clause **8.5 ends at 8.5.8** - there is no 8.5.9 or higher
- 2019 control counts: **controller 31** (7.2.1-7.2.8, 7.3.1-7.3.10, 7.4.1-7.4.9,
  7.5.1-7.5.4) and **processor 18** (8.2.1-8.2.6, 8.3.1, 8.4.1-8.4.3, 8.5.1-8.5.8) -
  any claim of additional 2019 controls beyond these ranges is false

### Shared Security Controls (Clause 6 → Table A.3)

In 2019, ISO 27701 incorporated all of ISO 27001/27002's control guidance into **Clause 6**,
resulting in 90+ sub-clauses covering security topics. Organizations needed an active ISO 27001
ISMS to satisfy these requirements.

In 2025, this was rationalized into **29 standalone controls in Table A.3**. These cover the
same security domains (access control, logging, cryptography, incident management, etc.) but
are now self-contained and implementable without ISO 27001.

**For organizations holding ISO 27001:2022:** Map your existing ISMS controls to A.3 in the
PIMS SoA - you are not implementing new controls, just cross-referencing existing evidence.

**For organizations without ISO 27001:** A.3 represents 29 controls that must now be
independently evidenced. This is the largest new gap for organizations transitioning
without an ISMS foundation.

### Controller Controls (Annex A → Table A.1)

| 2019 Reference | 2019 Control Name | 2025 Reference |
|---------------|-------------------|----------------|
| A.7.2.1 | Identify and document purpose | A.1.2.2 |
| A.7.2.2 | Identify lawful basis | A.1.2.3 |
| A.7.2.3 | Determine when and how consent is obtained | A.1.2.4 |
| A.7.2.4 | Obtain and record consent | A.1.2.5 |
| A.7.2.5 | Privacy impact assessment | A.1.2.6 |
| A.7.2.6 | Contracts with PII processors | A.1.2.7 |
| A.7.2.7 | Joint PII controller | A.1.2.8 |
| A.7.2.8 | Records related to processing PII | A.1.2.9 |
| A.7.3.1 | Determining and fulfilling obligations to PII principals | A.1.3.2 |
| A.7.3.2 | Determining information for PII principals | A.1.3.3 |
| A.7.3.3 | Providing information to PII principals | A.1.3.4 |
| A.7.3.4 | Mechanism to modify or withdraw consent | A.1.3.5 |
| A.7.3.5 | Mechanism to object to processing | A.1.3.6 |
| A.7.3.6 | Access, correction and erasure | A.1.3.7 |
| A.7.3.7 | Inform third parties | A.1.3.8 |
| A.7.3.8 | Providing copy of PII | A.1.3.9 |
| A.7.3.9 | Handling requests | A.1.3.10 |
| A.7.3.10 | Automated decision making | A.1.3.11 |
| A.7.4.1 | Limit collection | A.1.4.2 |
| A.7.4.2 | Limit processing | A.1.4.3 |
| A.7.4.3 | Accuracy and quality | A.1.4.4 |
| A.7.4.4 | PII minimization objectives | A.1.4.5 |
| A.7.4.5 | PII de-identification and deletion at the end of processing | A.1.4.6 |
| A.7.4.6 | Temporary files | A.1.4.7 |
| A.7.4.7 | Retention | A.1.4.8 |
| A.7.4.8 | Disposal | A.1.4.9 |
| A.7.4.9 | PII transmission controls | A.1.4.10 |
| A.7.5.1 | Basis for PII transfer | A.1.5.2 |
| A.7.5.2 | Countries for PII transfer | A.1.5.3 |
| A.7.5.3 | Records of transfer of PII | A.1.5.4 |
| A.7.5.4 | Records of PII disclosure to third parties | A.1.5.5 |

### Processor Controls (Annex B → Table A.2)

| 2019 Reference | 2019 Control Name | 2025 Reference |
|---------------|-------------------|----------------|
| B.8.2.1 | Customer agreement | A.2.2.2 |
| B.8.2.2 | Organization's purposes | A.2.2.3 |
| B.8.2.3 | Marketing and advertising use | A.2.2.4 |
| B.8.2.4 | Infringing instruction | A.2.2.5 |
| B.8.2.5 | Customer obligations | A.2.2.6 |
| B.8.2.6 | Records of processing PII | A.2.2.7 |
| B.8.3.1 | Obligations to PII principals | A.2.3.2 |
| B.8.4.1 | Temporary files | A.2.4.2 |
| B.8.4.2 | Return, transfer or disposal | A.2.4.3 |
| B.8.4.3 | PII transmission controls | A.2.4.4 |
| B.8.5.1 | Basis for PII transfer | A.2.5.2 |
| B.8.5.2 | Countries for PII transfer | A.2.5.3 |
| B.8.5.3 | Records of PII disclosures | A.2.5.4 |
| B.8.5.4 | Notification of PII disclosure requests | A.2.5.5 |
| B.8.5.5 | Legally binding PII disclosures | A.2.5.6 |
| B.8.5.6 | Disclosure of subcontractors | A.2.5.7 |
| B.8.5.7 | Engagement of a subcontractor to process PII | A.2.5.8 |
| B.8.5.8 | Change of subcontractor to process PII | A.2.5.9 |

### Security Controls (New: Table A.3)

The 2025 edition introduces **Table A.3** - 29 information security controls drawn
from ISO 27001/27002:2022 - which all organizations (controllers and processors) must
address in their SoA regardless of whether they hold ISO 27001 certification.

Organizations that already hold ISO 27001:2022 can reference their existing ISMS
controls as evidence for the A.3 requirements (the controls are aligned). Organizations
without ISO 27001 must demonstrate these controls independently.

---

## Gap Analysis for Transition

Run this gap analysis to identify what needs to change for the 2025 transition:

### Phase 1: Clause Structure Gap (Management System)

| Gap Area | 2019 Issue | 2025 Requirement |
|----------|-----------|-----------------|
| Own Clause 4–10 | Borrowed from ISO 27001 | PIMS must have own documented clause evidence |
| PIMS Scope (4.3) | May have been part of ISMS scope | Standalone PIMS scope document required |
| Privacy Policy (5.2) | May have been embedded in IS Policy | Dedicated privacy policy recommended |
| Privacy risk assessment (6.1) | Extension of ISMS risk process | PIMS must have documented privacy risk methodology |
| Standalone SoA (6.1) | Part of ISMS SoA | Standalone PIMS SoA required if not co-located |
| Internal audit (9.2) | May have been part of ISMS audit | PIMS audit scope must be explicitly defined |
| Management review (9.3) | Part of ISMS management review | PIMS review inputs/outputs must be explicit |

### Phase 2: Controller Control Renumbering (A.1 vs 2019 Annex A)

There are no new controller controls in A.1: all 31 of the 2019 Annex A controls
(7.2.1 through 7.5.4) carry over 1:1 under new A.1 numbering. A 2019-certified
controller already implements the substance of every A.1 control. Transition work
is a renumbering exercise, for example:
- **A.1.4.6 De-identification and Deletion** - carried over from 2019 control 7.4.5
- **A.1.4.8 Retention** - carried over from 2019 control 7.4.7
- **A.1.4.9 Disposal** - carried over from 2019 control 7.4.8
- **A.1.4.10 PII Transmission Controls** - carried over from 2019 control 7.4.9

Update the SoA and evidence references to the new A.1 IDs; do not re-implement
controls that are already in place.

### Phase 3: Processor Control Renumbering (A.2 vs 2019 Annex B)

Likewise, there are no new processor controls in A.2: all 18 of the 2019 Annex B
controls (8.2.1 through 8.5.8) carry over 1:1, for example:
- **A.2.4.4 PII Transmission Controls** - carried over from 2019 control 8.4.3
- **A.2.5.8 Engagement of a Subcontractor** - carried over from 2019 control 8.5.7
- **A.2.5.9 Change of Subcontractor** - carried over from 2019 control 8.5.8

Re-map existing evidence to the new A.2 IDs in the PIMS SoA.

### Phase 4: Security Control Gap (Clause 6 → A.3)

The 2019 Clause 6 contained 90+ sub-clauses drawing from ISO 27001/27002. These are now
rationalized into 29 discrete controls in Table A.3. This is a restructuring, not wholesale
new requirements - but organizations must now address A.3 explicitly in their PIMS SoA.

If the organization **holds ISO 27001:2022**:
- Map existing ISMS controls to the corresponding A.3 controls
- Document the mapping in the PIMS SoA (e.g., "A.3.25 Logging - fully implemented via
  ISMS control A.8.15/A.8.16; see evidence reference [SIEM-001]")
- No new implementation work should be required for existing ISMS holders

If the organization does **not** hold ISO 27001:2022:
- Review all 29 A.3 controls against current security practices
- Any gaps must be implemented and evidenced independently
- This is the single largest new work area for non-ISMS organizations

---

## Transition Audit Steps

Certification bodies will typically require:

1. **Gap analysis** against 2025 requirements (documented)
2. **Updated PIMS documentation**:
   - Revised PIMS Scope
   - Updated or new standalone Privacy Policy
   - Revised privacy risk assessment to include new controls
   - New standalone PIMS Statement of Applicability (including A.3)
   - Updated Records of Processing Activities
3. **Re-mapped control evidence**:
   - Existing controller evidence re-referenced to A.1 IDs (e.g., retention
     evidence from 2019 control 7.4.7 now cited under A.1.4.8)
   - Existing processor evidence re-referenced to A.2 IDs (e.g., subcontractor
     processes from 8.5.7/8.5.8 now cited under A.2.5.8/A.2.5.9)
   - A.3 security controls (if not ISO 27001 certified)
4. **Transition audit** - typically a focused assessment on the gap areas; full
   recertification not usually required if the gap is well-managed
5. **Updated SoA** reflecting 2025 control IDs (A.1.x, A.2.x, A.3.x)

---

## Recommended Transition Timeline (for the October 31, 2028 Deadline)

| Phase | Target | Actions |
|-------|--------|---------|
| Months 1–3 | Gap analysis complete | Run full 2019→2025 gap assessment; produce gap register |
| Months 3–6 | Documentation updated | Revise scope, policy, risk assessment, SoA |
| Months 6–12 | Controls re-mapped | Re-reference A.1/A.2 evidence to new IDs; address A.3 controls if no ISO 27001 ISMS |
| Month 12+ | Internal audit | Internal audit against 2025 requirements |
| Month 18–24 | Transition audit | Engage certification body for transition audit |
| Before October 31, 2028 | Transition complete | New 2025 certificate issued |

> **Recommendation**: Do not wait until 2027 to begin. Certification bodies will
> face high demand as the deadline approaches.
