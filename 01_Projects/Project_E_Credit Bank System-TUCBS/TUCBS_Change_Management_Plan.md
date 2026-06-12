# TUCBS Change Management Plan (CMP)

## 1. Purpose & Scope

### 1.1 Purpose
This Change Management Plan establishes the formal process for controlling scope, schedule, cost, and quality changes throughout the TUCBS project. Its primary purpose is to protect the contractor from uncompensated work and protect the university from uncontrolled cost and schedule overruns.

### 1.2 Scope Baseline
The Scope Baseline for this project is defined by:
- **TOR v1.2** signed as part of the contract
- **FSD (Functional Specification Document)** signed at M1
- **Approved Change Requests (CRs)** accumulated during the project

Any work beyond this baseline is out of scope and requires a formal Change Request.

### 1.3 Why This Plan Is Critical for Government Projects
Thai government IT projects are particularly vulnerable to:
- **Verbal scope creep**: Requests made in meetings that gradually expand scope
- **"It's already in the TOR" disputes**: Ambiguous TOR language interpreted differently
- **Benchmark shifting**: Acceptance criteria that change after development begins
- **Phase 2 bleed**: Future features (explicitly listed in TOR 3.12) being requested for Phase 1

This plan provides the mechanism to document, assess, and formally respond to all change requests.

---

## 2. Roles and Responsibilities

| Role | Party | Responsibility |
|---|---|---|
| Change Requestor | Either party | Initiates CR with completed form |
| Contractor PM | Contractor | Assesses impact, prepares response within 5 business days |
| TU Project Manager | Thammasat University | First-level approver for small changes |
| TU Committee | Thammasat University | Approver for medium/large changes |
| University Executive | Thammasat University | Approver for major changes (>14 days / >฿200,000) |
| Change Control Board | Both parties | Monthly review of all open/approved CRs |

---

## 3. Change Request Process

### 3.1 Step-by-Step Process

```
STEP 1: IDENTIFY
A change is needed or requested.
Either party identifies it.

STEP 2: DOCUMENT
Requestor completes CR Form (TUCBS_Change_Request_Form.html)
CR gets a unique number: CR-TUCBS-YYYY-NNN
Supporting documents attached.

STEP 3: SCREEN
Contractor PM screens within 2 business days:
- Is this in TOR Section 3.12 Out-of-Scope? → REJECT immediately, no assessment needed
- Is this already covered by TOR? → Document TOR section reference, close as No Change
- Is this a genuine change? → Proceed to Impact Assessment

STEP 4: ASSESS IMPACT
Contractor PM assesses within 5 business days:
- Schedule impact (days)
- Cost impact (฿)
- Quality/risk impact
- PDPA/compliance impact

STEP 5: ROUTE FOR APPROVAL
Based on impact:
≤3 days + ≤฿50,000 → TU Project Manager (3 business days)
4–14 days OR ฿50,001–200,000 → TU Committee (7 business days)
>14 days OR >฿200,000 → University Executive (14 business days)

STEP 6: DECISION
Approve → CR signed by both parties → Work begins → Cost/schedule adjusted
Reject → Written rejection with reason
Defer → Logged for Phase 2
Modify → Revised CR submitted

STEP 7: IMPLEMENT
Work starts ONLY after signed CR
Track separately from baseline
Update project schedule and budget

STEP 8: VERIFY
At next milestone: verify CR work was delivered
Update Change Log
```

### 3.2 Response Time Standards

| CR Size | Assessment (Contractor) | Approval (Client) |
|---|---|---|
| Small (≤3 days, ≤฿50k) | 2 business days | 3 business days |
| Medium (4–14 days, ฿50k–200k) | 3 business days | 7 business days |
| Large (>14 days, >฿200k) | 5 business days | 14 business days |

---

## 4. Scope Baseline Protection

### 4.1 The Freeze Point
At M1 acceptance (Day 84), the scope is FROZEN:
- FSD signed by both parties = scope baseline locked
- Any deviation after this point requires a formal CR
- "But we discussed it in the meeting" is NOT valid without signed Meeting Minutes referencing a specific approved change

### 4.2 TOR Section 3.12 — Hard Out-of-Scope List
The following items are explicitly excluded from Phase 1. Any request for these MUST be rejected and documented:

| Item | Response |
|---|---|
| AI Production System (Auto Credit Transfer, ML Matching) | REJECT — Phase 2 only (TOR 3.12) |
| NCBS (National Credit Bank) connection | REJECT — waiting for national system readiness |
| Mobile Native Application | REJECT — Phase 1 = Web Responsive only |
| Advanced Analytics Dashboard | REJECT — Phase 1 = Operational Dashboard only |
| Career Path Analytics + AI Job Matching | REJECT — Phase 2 only |
| Data Migration > 5 years back | REJECT — only last 5 years in scope |

### 4.3 Verbal Change Prevention Protocol
**Every meeting must produce:**
1. Written Meeting Minutes (use TUCBS_Meeting_Minutes_Template)
2. Action items with clear owner and due date
3. Any "informal requests" converted to formal CR if they represent scope change
4. Minutes signed by both TU PM and Contractor PM within 3 business days of meeting

**Script to use when verbal change request occurs:**
> "I've noted your request for [X]. Based on our current TOR/scope baseline, this appears to be a change. I'll prepare a Change Request form for formal assessment. In the meantime, our team cannot begin work on this item until we have a signed CR."

---

## 5. Change Impact Assessment Framework

### 5.1 Schedule Impact
Calculate:
- Direct development effort (person-days)
- Testing effort (add 30% of development effort)
- Documentation effort (add 20% of development effort)
- Bureaucratic buffer for TU approval (add 7 days minimum)
- Impact on dependent tasks and milestones

### 5.2 Cost Impact
Calculate:
- Development effort × daily rate
- Testing effort × daily rate
- Documentation effort × daily rate
- Cloud infrastructure adjustments (if any)
- Add 15% contingency for government project complexity

### 5.3 PDPA Impact Check
Any change that affects:
- Personal data fields → Requires PDPA impact assessment
- Data access patterns → Requires RBAC review
- Data retention → Requires policy update
- External data sharing → Requires new consent flows

---

## 6. Change Categories

### Category A — Administrative Changes (No CR Required)
- Clarification of existing requirements with no development impact
- Correction of documentation errors (typos, formatting)
- Meeting rescheduling

### Category B — Minor Changes (Simplified CR)
- UI/UX adjustments within approved wireframes
- Additional report columns (non-structural)
- Label/text changes in existing screens
- Impact: ≤1 day, ≤฿10,000

### Category C — Standard Changes (Full CR Required)
- New features not in TOR
- Modified workflow logic
- New integrations
- Performance requirement changes
- Impact: 2–14 days, ฿10,001–200,000

### Category D — Major Changes (Executive Approval Required)
- Scope additions >14 days
- Budget changes >฿200,000
- Architecture changes
- Security/PDPA requirement changes
- Impact: >14 days, >฿200,000

### Category E — Rejected (Out-of-Scope, TOR 3.12)
- All items listed in TOR Section 3.12
- AI production systems
- NCBS integration
- Mobile native app
- Always rejected at screening stage

---

## 7. Protecting Against Scope Creep — Contractor's Defense Checklist

### Before Every Meeting
- [ ] Review open CRs and their status
- [ ] Prepare agenda in advance (share with TU PM)
- [ ] Bring CR form templates

### During Every Meeting
- [ ] Take detailed notes
- [ ] Identify any "new requests" immediately
- [ ] Say the verbal change prevention script when needed
- [ ] Do NOT say "yes" to any new work verbally

### After Every Meeting
- [ ] Complete Meeting Minutes within 3 business days
- [ ] Convert any change requests to formal CRs
- [ ] Send Minutes to TU PM for signature
- [ ] File signed Minutes in project records

### Monthly
- [ ] Change Control Board review meeting
- [ ] Update Change Log in TUCBS_Change_Request_Form.html
- [ ] Report total approved scope change cost to date
- [ ] Flag any unsigned CRs that work has been started on (RISK)

---

## 8. Change Escalation Process

### If TU refuses to sign a CR but wants work done:
1. Document the request in writing (email) — "As discussed, the request for [X] has been submitted as CR-TUCBS-[N]. Work cannot begin until this CR is approved and signed."
2. If verbal pressure continues: escalate to your company's legal counsel
3. Do NOT start work on unsigned CRs under any circumstances

### If TU claims something is "already in TOR" but you disagree:
1. Request the specific TOR section number in writing
2. Review the TOR together in a formal meeting with Minutes
3. If genuinely ambiguous: treat as a CR and negotiate
4. Document your interpretation in the CR assessment

---

## 9. Extension Clause Activation (TOR Section 7)

### When you can request timeline extension:
The delay must be caused by Thammasat University, specifically:
- Failure to provide API access/documentation (Registrar, TUXSA, TU-NEXT)
- Delayed committee meeting for milestone sign-off
- Late response to document review requests

### How to activate:
1. Send written advance notice as soon as delay is identified
2. Include: what was requested, when, expected impact on schedule
3. Keep all email/letter records
4. Submit formal extension request with evidence package

### Evidence package contents:
- Copy of original API request letter with date
- All follow-up correspondence
- Timeline showing expected vs actual delivery
- Calculated day impact on project schedule

---

## 10. Appendix: Key Reference Numbers

| Item | Value |
|---|---|
| Total Budget | ฿7,605,000 |
| Max Project Duration | 240 days |
| M1 Payment | ฿1,521,000 (Day 84) |
| M2 Payment | ฿2,281,500 (Day 168) |
| M3 Payment | ฿2,281,500 (Day 210) |
| M4 Payment | ฿1,521,000 (Day 240) |
| UAT Zero-Bug Requirement | Zero Critical + Zero Major |
| Production Stability Requirement | 7 consecutive business days |
| Warranty Period | 3 years post Go-Live |
| On-site Maintenance Staff | 1 person, min 2 days/week |
| SLA Critical Response | 4 hours (Mon–Fri 09:00–18:00) |
| SLA Major Response | 1 business day |
| SLA Minor Response | 2 business days |
