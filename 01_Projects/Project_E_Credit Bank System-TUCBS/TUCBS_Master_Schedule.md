# TUCBS Master Schedule — Project Execution Plan

## Project Overview

- **Project**: Thammasat University Credit Bank System (TUCBS)
- **Client**: Thammasat University
- **TOR Version**: v1.2
- **Total Budget**: ฿7,605,000
- **Project Duration**: 240 calendar days from contract signing date
- **Contract Type**: Fixed-Price Government Contract (Thailand)

---

## Budget Breakdown

| Category | Amount (฿) | Notes |
|---|---|---|
| Development (incl. licenses + training) | 6,485,000 | |
| Cloud Infrastructure (20 months: dev + Year 1 production) | 400,000 | Year 2–3 cloud: TU separate budget |
| Maintenance Personnel (3 years, 1 staff, 2 days/week on-site) | 720,000 | |
| **TOTAL** | **7,605,000** | |

---

## Payment Milestones

| Milestone | % | Amount (฿) | Trigger Day | Acceptance Criteria |
|---|---|---|---|---|
| M1 — Design | 20% | 1,521,000 | Day 84 | FSD + Architecture + DB Schema + Wireframes — all signed by client committee |
| M2 — Development | 30% | 2,281,500 | Day 168 | All modules in DEV/SIT, SIT report passed and signed |
| M3 — UAT | 30% | 2,281,500 | Day 210 | UAT passed with ZERO Critical + ZERO Major bugs remaining |
| M4 — Go-Live | 20% | 1,521,000 | Day 240 | Production stable 7+ business days, all docs delivered, training complete |

---

## Master Schedule (Day-by-Day Breakdown)

### PHASE 1 — Analysis & Design (Day 1–84)

**Active Work Period: Day 1–70**
**Bureaucratic Buffer: Day 71–84 (14 days)**

#### Week 1–2 (Day 1–14): Project Initiation

- Day 1–7: Project kickoff, team onboarding, workspace setup
- Day 8–14: Formal Kickoff Committee Meeting (must schedule 7+ days in advance), obtain system access credentials, sign project charter
- **Bureaucratic Note**: Government kickoff meetings require formal invitation letters, attendance lists, and signed minutes

#### Week 3–8 (Day 15–42): Requirements Gathering

- Day 15–28: Stakeholder interviews (Registrar, TUXSA, TU-NEXT, Academic Dept, IT Dept)
- Day 29–42: Requirements workshops, process mapping, as-is/to-be analysis
- **API Request**: Send formal written requests for Registrar + TUXSA + TU-NEXT API documentation by Day 15 (see API Integration Request Letter template)

#### Week 9–14 (Day 43–70): Document Drafting

- Day 43–55: Functional Specification Document (FSD) — User Stories, Use Cases, Acceptance Criteria for all 10+ modules
- Day 50–60: System Architecture Document — Logical, Physical, Network Diagram
- Day 55–63: Database Schema Design for all modules
- Day 58–70: UX/UI Wireframes for every module (all user roles)
- Day 64–70: Internal review and revision round

#### Day 71–84: BUREAUCRATIC BUFFER (14 days)

**What happens during this buffer:**

1. Day 71–73: Submit all documents to TU Project Manager
2. Day 74–77: TU Project Manager internal review
3. Day 78–80: Document routing to Committee members (เวียนเอกสาร)
4. Day 81–83: Committee review meeting + revision requests
5. Day 84: Final sign-off + M1 payment trigger

**Documents required for M1:**

- [ ] Functional Specification Document (FSD)
- [ ] System Architecture Document
- [ ] Database Schema Design
- [ ] UX/UI Wireframes (all modules)
- [ ] Presentation to client committee
- [ ] Signed acceptance letter

---

### PHASE 2 — Development (Day 85–168)

**Active Work Period: Day 85–161**
**Bureaucratic Buffer: Day 162–168 (7 days)**

#### Week 1 (Day 85–91): Setup + API Negotiation — CRITICAL PATH

- Day 85–87: Development environment setup (DEV + SIT)
- Day 85–91: **CRITICAL — Obtain API access** from Registrar, TUXSA, TU-NEXT
- If APIs not available by Day 100: formally trigger extension clause with written evidence

#### Week 2–6 (Day 92–119): Development Batch 1

Modules (in parallel where possible):

- REQ-101–109: Credit Bank & Learning Accumulation
- REQ-201–210: Learner Profile Management
- REQ-301–310: Identity Resolution & MDM

#### Week 7–9 (Day 120–140): Development Batch 2

- REQ-401–406: Course & Learning Pathway Management
- REQ-501–507: Credit Transfer & Workflow
- REQ-601–615: Co-op & MOU Matching Platform

#### Week 10–12 (Day 141–154): Development Batch 3

- REQ-701–708: Integration & API Platform
- REQ-801–812: Data Architecture & Governance (PDPA compliance)
- REQ-901–906: Reporting & Dashboard
- REQ-1001–1008: AI-Ready Architecture

#### Week 13 (Day 155–161): System Integration Test (SIT) — CRITICAL PATH

- Execute SIT per agreed test plan
- All modules cross-integration tested
- SIT Report prepared

#### Day 162–168: BUREAUCRATIC BUFFER (7 days)

**What happens:**

1. Submit SIT Report to TU Project Manager
2. TU IT team reviews source code and test results
3. Committee verification meeting
4. M2 payment trigger

---

### PHASE 3 — UAT (Day 169–210)

**Active Work Period: Day 169–203**
**Bureaucratic Buffer: Day 204–210 (7 days)**

#### Day 169–175: UAT Preparation

- Deploy to UAT environment
- Prepare UAT test plan (agree with TU before execution)
- Brief TU user testers by role

#### Day 176–196: UAT Execution (3 rounds)

- Round 1 (Day 176–183): Initial UAT
- Bug fixing between rounds
- Round 2 (Day 184–189): Re-test
- Round 3 (Day 190–196): Final UAT pass

#### Day 197–203: Bug Fixing — CRITICAL PATH

- Fix all Critical + Major bugs identified in UAT
- Regression testing
- **PAYMENT GATE: Zero Critical + Zero Major bugs required**

#### Day 204–210: BUREAUCRATIC BUFFER (7 days)

**What happens:**

1. Submit UAT Report with bug closure evidence
2. TU UAT committee sign-off
3. Formal acceptance of UAT results
4. M3 payment trigger

---

### PHASE 4 — Go-Live (Day 211–240)

**Active Work Period: Day 211–233**
**Bureaucratic Buffer: Day 234–240 (7 days)**

#### Day 211–214: Production Deployment — CRITICAL PATH

- Deploy to Production environment
- DNS cutover, SSL, monitoring active

#### Day 215–224: Production Stability — CRITICAL PATH

- **7 consecutive business days** of stable operation required
- Monitor uptime (target 99%)
- Any Critical incident resets the 7-day counter

#### Day 225–233: Documentation + Training

- Finalize all documents (latest version at delivery)
- User training by role (6 roles minimum)
- Prepare physical deliverables

#### Day 234–240: BUREAUCRATIC BUFFER (7 days)

**What happens:**

1. Submit all final documents
2. Physical delivery: Thumb Drive ≥8GB + 1 Hard Copy
3. Final committee acceptance meeting
4. Handover ceremony (government projects often require formal ceremony)
5. M4 payment trigger

---

## Critical Path Summary

The Critical Path is the sequence of tasks where any delay directly delays the final delivery date and may block payment.

```
[M1 Sign-off Day 84]
       |
[API Access Secured Day 85–100] <-- RISK: TU may not provide APIs on time
       |
[All Modules Developed Day 154]
       |
[SIT Passed Day 161]
       |
[UAT Zero-Bug Day 203] <-- RISK: Bug count at UAT determines if M3 is on time
       |
[Production Stable 7 Days Day 224] <-- RISK: Any incident resets counter
       |
[M4 Acceptance Day 240]
```

**Critical Path Duration**: 156 working days of actual tasks + 35 days bureaucratic buffer = 191 days within 240-day window (49 days float available for unexpected delays)

---

## Risk Register Summary

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| TU APIs not available on time | HIGH | CRITICAL | Send formal written request Day 1; document all follow-ups |
| Committee unavailable for sign-off | MEDIUM | HIGH | Schedule committee meeting dates at kickoff |
| M3 blocked by bugs | MEDIUM | CRITICAL | Define bug severity criteria at M1 (get client signature) |
| Scope creep via verbal requests | HIGH | HIGH | Meeting Minutes signed after every meeting |
| Thai documentation effort underestimated | MEDIUM | HIGH | Budget dedicated Thai technical writer |
| PDPA non-compliance | LOW | CRITICAL | PDPA checklist review at M2 and M3 |

---

## Timeline Extension Clause (TOR Section 7)

**You MAY request a timeline extension ONLY if:**

1. The delay is caused by TU failing to provide APIs, data, or approvals
2. You have documented advance written requests with timestamps
3. You submit a formal extension request with evidence

**Action required from Day 1:**

- Send API Integration Request Letters to Registrar, TUXSA, TU-NEXT
- Keep a Communication Log of all requests and responses
- If no response within 7 days, send follow-up in writing

---

## Out-of-Scope Reference (TOR Section 3.12)

The following are explicitly NOT in this contract. Any request to add these must be handled via Change Request:

- AI Production System (Auto Credit Transfer, ML Matching, Recommendation Engine)
- NCBS (National Credit Bank) connection
- Mobile Native Application (Phase 1 = Web Responsive only)
- Advanced Analytics Dashboard
- Career Path Analytics + AI-based Job Matching
- Data Migration > 5 years back

---

## Document Delivery Requirements (TOR Section 8.2)

All documents must be:

- [ ] Written in Thai language (English technical terms allowed)
- [ ] Format: Microsoft Word (.docx) + PDF
- [ ] API Documentation: OpenAPI Specification v3.0+
- [ ] Delivered on Thumb Drive ≥8GB AND 1 Hard Copy
- [ ] Updated to latest version on delivery date

User Manuals required separately for each role:

- [ ] Current Student
- [ ] Alumni
- [ ] External/Public Learner
- [ ] Faculty (อาจารย์)
- [ ] University Staff (เจ้าหน้าที่)
- [ ] System Administrator
